Vulkan Grass Rendering
==================================

**University of Pennsylvania, CIS 565: GPU Programming and Architecture, Project 5**

* Yichen Huang
    - [LinkedIn](https://www.linkedin.com/in/yichen-huang-970b582bb/), [personal website](https://as7tesia.com/)
* Tested on: Windows 11, AMD Ryzen 9 5950X, 64GB, RTX 5070 Ti 16GB

<p align="center">
  <img src="img/readme/overview.gif" alt="Overview">
  <br>
  <em>Fly-through of 1M blades on a 128 m procedural terrain, all three culling tests enabled (<a href="https://media.as7tesia.com/technical/vulkan-grass/overview.mp4">1080p video</a>; FPS looks low in the GIF due to compression)</em>
</p>

## Overview

This is a real-time grass renderer in Vulkan based on Jahrmann and Wimmer's *Responsive Real-Time Grass Rendering for General 3D Scenes*, built for CIS 5650 at the University of Pennsylvania. The goal is to simulate and draw a million individual blades of grass across a 128 m procedural terrain without pre-storing triangle meshes or looping back to the CPU each frame.

## Architecture

Every frame is split into a compute pass that simulates and culls every blade, followed by a graphics pass that draws the terrain and tessellates only the blades that survived culling.

```mermaid
flowchart LR
    RST["Reset draw count<br/>to zero"] --> COMP

    subgraph Compute["Compute Pass (per blade)"]
        direction LR
        COMP["Forces &amp;<br/>state validation"] --> CULL["Orientation, frustum<br/>&amp; distance culling"]
        CULL --> PACK["Subgroup compaction<br/>into culled buffer"]
    end

    PACK --> TESS
    TERR["Procedural terrain<br/>draw"] --> OUT

    subgraph Graphics["Graphics Pass (indirect draw)"]
        direction LR
        TESS["Tessellate surviving<br/>Bezier patches (2 x 8)"] --> SHADE["Double-sided<br/>Lambert shading"]
    end

    SHADE --> OUT["Present"]

    classDef context fill:transparent,stroke:#88888899,stroke-dasharray:4 3,color:#777777
    classDef comp fill:#76b9002e,stroke:#76b900,stroke-width:1.5px
    classDef gfx fill:#a41e222e,stroke:#a41e22,stroke-width:1.5px
    class RST,TERR,OUT context
    class COMP,CULL,PACK comp
    class TESS,SHADE gfx
```

*Green: GPU compute simulation, culling, and compaction. Red: GPU indirect draw and tessellation. Dashed: per-frame setup, terrain draw, and present.*

Because the surviving blade count is written directly into an indirect draw buffer on the GPU, the CPU never has to read back how many blades passed culling. It just records one indirect draw call and lets the GPU issue exactly that many patches.

## Blade Representation & Tessellation

Storing a full triangle mesh for a million animated blades would burn through memory and bandwidth just updating vertices every frame. Instead, each blade is stored as a compact quadratic Bezier curve: a base point pinned to the terrain, a tip point that the physics simulation actually moves around, and a middle control point that shapes the arch of the curve. Per-blade properties like facing angle, height, width, and stiffness ride along in the unused fourth channel of those four vectors, so one blade takes 64 bytes total.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/readme/fig-blade-model-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/readme/fig-blade-model-light.svg">
    <img alt="Quadratic Bezier grass blade model and GPU-tessellated tapered mesh" src="img/readme/fig-blade-model-dark.svg">
  </picture>
</p>

When it is time to draw, each surviving blade enters the graphics pipeline as a single-point patch. The tessellation stage splits it into a `2 x 8` quad grid, evaluates positions along the Bezier curve with de Casteljau, and narrows the width toward the top so both edges pinch cleanly into a point at the tip. Both sides of the blade are shaded with a simple double-sided Lambert lighting term and a root-to-tip green gradient.

One small edge case pops up on completely upright blades: before any forces bend the blade, the middle control point sits right on top of the tip, so the curve tangent vanishes right at the tip vertex and produces an invalid normal. Falling back to the base-to-middle direction whenever the tangent gets near zero avoids NaN shading on static or stiff blades.

<p align="center">
  <img src="img/readme/stage_static.jpg" alt="Static blades" width="80%">
  <br>
  <em>Static blades only, before any forces are applied.</em>
</p>

## Forces & State Validation

Every frame, the compute pass updates each blade's tip by combining three forces (with frame delta clamped so a stall cannot launch blades across the map):

- **Gravity**: pulls downward, plus a smaller forward nudge along the blade's facing direction. Without that forward component, perfectly upright blades would just compress straight down instead of arching over naturally.
- **Recovery**: a spring pulling the tip back toward its upright rest position, scaled by each blade's stiffness so stiffer blades snap back faster.
- **Wind**: a field of layered sine waves across world position and time, paired with a slower envelope so gusts rise and fall. The wave frequencies are deliberately not multiples of each other, otherwise a visible repeating grid pattern shows up across the field. Wind impact is also scaled down for blades that are already bent flat along the wind direction, so gusts bend upright grass strongly without pinning already-flat blades even harder.

Just integrating forces on the tip is not enough on its own. Strong wind or gravity would easily push the tip below the ground or stretch a blade to twice its original height like rubber. So right after moving the tip, a state validation step runs three corrections:

1. Push the tip back above the ground plane if it dipped below the blade's base.
2. Rebuild the middle arch control point based on how far the tip has leaned horizontally, keeping a slight arch even when a blade is pushed almost flat.
3. Estimate the quadratic Bezier curve's arc length and rescale both the middle control point and the tip so the curve stays locked to the blade's rest height.

| Gravity and recovery | Wind |
| :---: | :---: |
| ![Gravity](img/readme/stage_gravity.gif) | ![Wind](img/readme/stage_wind.gif) |

## GPU Culling & Compaction

Simulating a million Bezier points in compute is fairly cheap, while tessellating and rasterizing a million tiny blades into 16+ triangles each is what actually eats frame time. To cut down what reaches the graphics pipeline, every blade runs through three culling tests right after simulation in the same compute pass:

- **Orientation**: if the camera is looking almost edge-on along a blade's width, the blade would only cover a sub-pixel sliver anyway and alias badly, so we drop it.
- **Frustum**: a blade is culled only if its base, its curve midpoint, and its tip all fall outside the view frustum. I added a 10% margin around the frustum edges so curved blades leaning into frame do not pop in and out right at the border.
- **Distance**: blades within 15 m of the camera (measured along the ground) are all kept. From 15 m out to 120 m, density drops by a tenth across 9 evenly spaced steps, and anything past 120 m is dropped completely. Instead of thinning randomly, each blade tests its own index against the step bucket, which is deterministic so distant grass does not flicker frame to frame as the camera moves.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/readme/fig-culling-tests-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="img/readme/fig-culling-tests-light.svg">
    <img alt="Three per-blade compute culling tests: orientation, frustum with margin, and distance thinning" src="img/readme/fig-culling-tests-dark.svg">
  </picture>
</p>

Surviving blades have to be packed tightly into a second buffer for the indirect draw. Rather than having every visible thread hammer a single global counter with an atomic increment, each subgroup ballots which lanes survived, elects one lane to reserve room for the whole subgroup with a single atomic add, and lets each visible lane write into its own offset.

## Terrain & Lushness

A flat plane makes a million blades look artificial pretty quickly, so the field sits on a 128 m procedural terrain generated from five octaves of Perlin noise, with hills rising up to about 6 m. Each octave gets a small offset so they do not all share Perlin's zeros along integer grid lines.

A second, lower-frequency noise field gives every point on the map a lushness value. Blades are placed using rejection sampling against that lushness field, so lush patches naturally grow denser, taller, and wider blades while sparser spots expose more dirt. The terrain's vertex colors mix two soil browns and a moss tone by lushness, with fine value noise added in the fragment shader so the underlying 0.5 m mesh grid does not show through.

One subtle detail: when placing blade bases on the ground, querying terrain height uses the exact same triangle diagonal split as the terrain mesh rather than bilinear interpolation. That way blade roots sit flush on sloped ground instead of slightly floating or sinking on steep hills.

## Performance

All numbers come from a Release build with validation layers off at 1920x1080, with the simulation stepped at a fixed 1/60 s. GPU timestamp queries wrap the compute dispatch and the terrain and grass draws. Each run reports the median of 300 frames, and each data point is the fastest of 3 interleaved runs. (Past 65,535 workgroups, the compute pass switches to a 2D dispatch so the 4M and 16M sweeps do not hit Vulkan's per-dimension dispatch limit.)

### Blade count

![GPU frame time vs blade count](img/readme/chart_blade_count.png)

Frame time grows linearly with blade count, apart from a small fixed cost below about 64K blades. From 1M blades up, culling roughly halves the frame time, since every blade is still simulated and tested in compute each frame while far fewer reach tessellation and rasterization.

### Culling tests

![Culling tests at 1M blades](img/readme/chart_culling.png)

With all three culling tests on, about 17% of the blades are drawn and the frame drops from 1.70 ms to 0.80 ms, of which 0.17 ms is the compute pass.

The interesting surprise here is how much each test saves relative to how many blades it removes. Distance culling still keeps two thirds of the blades in this view, yet saves 0.61 ms. Frustum culling removes 57% of the blades and saves only 0.09 ms. My guess is that off-screen blades were already cheap, since the rasterizer clips them after tessellation and they never produce fragments, while far-away blades that distance culling thins out are still on screen as huge piles of tiny sub-pixel triangles, which rasterize poorly. Orientation culling removes 27% of the blades and saves 0.40 ms.

### Compaction and buffer memory

- **Subgroup ballot vs plain atomic add**: there was no measurable difference in the compute pass at 1M or 4M blades, with or without culling. I believe NVIDIA's compiler already aggregates atomics to a single address within a warp, which is basically what the subgroup ballot does by hand.
- **VRAM vs system memory for the culled buffer**: the starter code allocated the culled blade buffer as host-visible, which on this machine landed in system memory. With no culling at 1M blades (64 bytes per blade), the compute pass was writing 64 MB and the vertex fetch was reading 64 MB back across PCIe every single frame, taking 22.2 ms instead of 1.70 ms. Moving that buffer to device-local VRAM fixed it immediately.

## Controls & Building

- **Controls**: basically the same as Unreal Engine (hold RMB + WASD/QE to fly around).
- **Building**:
  - `src/CMakeLists.txt` passes `--target-env vulkan1.1` to `glslangValidator` so SPIR-V 1.3 subgroup ballots compile.
  - CMake 4 cannot configure the bundled GLFW (it sets policy `CMP0042` to `OLD`), so I configured with the CMake 3.29 that ships with Visual Studio 2022.

## Credits

- Jahrmann and Wimmer, [Responsive Real-Time Grass Rendering for General 3D Scenes](https://www.cg.tuwien.ac.at/research/publications/2017/JAHRMANN-2017-RRTG/JAHRMANN-2017-RRTG-draft.pdf), I3D 2017
- [GLM](https://github.com/g-truc/glm) for math and Perlin noise

## Tools Used

Vulkan, GLSL, C++, GLM, GLFW, CMake
