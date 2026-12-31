## Overview

**myrt_tuple** is a native C++ ray-tracing engine for generating images from procedurally defined 3D scenes, with extensive geometry/material experimentation support, CPU multithreading, optional photon mapping, and selective OpenCL mesh acceleration. It is primarily an experimentation and rendering project, not a GUI application: scene geometry, cameras, materials, and render settings are defined in C++ source, compiled into the executable, and rendered to a PPM image.

## Functional features

### Scene and geometry construction
- Standard primitives: spheres, planes, cylinders, cones, discs, triangles, tori, ellipsoids, and quadrics in `primitives/`.
- Constructive solid geometry: union, intersection, subtraction, and XOR in `CSG/`.
- Parametric and mathematical surfaces: knots, Möbius strips, helices, Riemann surfaces, and custom parametric primitives in `builders/`.
- Fractal and implicit surfaces, including Mandelbrot/Julia-style bulbs, gyroids, and custom isosurfaces in `shapes/`.
- External triangle-mesh import through `PLYShape.h`, with spatial acceleration structures.
- Object positioning through translation and rotation using `Mark.h`.

### Materials and textures
- Diffuse, specular/glossy, reflective, refractive, and translucent surface behavior.
- Planar or volumetric texture mapping through `Shape.h`.
- Procedural clouds, marble, wood, fire, stripes, checkerboards, Perlin noise, and zebra patterns in `textures/`.
- Image-based textures, bump maps, and surface carving/displacement.
- Volumetric color absorption and fading, including Beer–Lambert-style attenuation.

### Lighting and rendering
- Ambient illumination plus point, infinite/directional, and spherical area lights.
- Soft shadows and sampled specular highlights from area lights.
- Recursive reflection and refraction, including total-internal-reflection handling.
- Optional photon-map generation and photon-based illumination for global-illumination-style effects.
- Camera focus and depth-of-field sampling.
- Adjustable antialiasing, shadow sampling, and focus sampling through `RendererQuality.h`.
- Multithreaded rendering with progress, throughput, estimated time remaining, and CPU/memory statistics.
- PPM output: binary P6 by default, with P3 also supported by `Picture.h`.

The active `mobiustore.scn` demonstrates several of these features together: a reflective Möbius torus, refractive/translucent torus knots, a procedurally textured and bump-mapped plane, and a spherical area light.

![Mobius tore](scenes/samples/mobiustore.jpg)

## Technical architecture

### Build and language
- Written in C++ and built with architecture-specific Makefiles.
- `Makefile.x86_64` uses native CPU tuning, `-O3`, `-ffast-math`, pthreads, and OpenCL support.
- `myrt.mk` builds modular static libraries for system utilities, mathematics, iterators, textures, primitives, CSG, builders, shapes, and rendering, then links them into the executable.
- The project includes custom infrastructure rather than relying heavily on external libraries: collections, smart pointers, locks, binary trees, iterators, mathematical tuples/vectors, and image canvases.

### Compile-time scene definition
`myrt.h` selects a scene by preprocessor-including one file from `scenes/`. Despite the `.scn` extension, these are **C++ source snippets**, not configuration files parsed at runtime.

Each scene supplies:
- `buildScene()` to create geometry, materials, lights, and optional photon boxes.
- `setCamera()` to configure the camera.
- `setRendererQuality()` to configure rendering quality.

`main()` initializes randomness, builds the scene and camera, invokes the renderer, and writes `rt_<seed>.ppm`.

### Rendering pipeline
`Renderer.cpp` implements:
1. Camera-ray generation, including antialiasing and depth-of-field samples.
2. Scene intersection and nearest-hit calculation.
3. Direct lighting, shadow rays, and specular highlights.
4. Recursive reflected and refracted rays.
5. Optional photon-map contribution.
6. Volumetric absorption and color accumulation.

The core path is visible in `computeRays()` and `computeColors()`.

### Concurrency and acceleration
- A custom pthread wrapper distributes pixels and photon-generation work across CPU cores.
- Shared work is coordinated with locks and progress counters; iterator state is kept per thread.
- `Thread.cpp` implements thread creation, joining, cancellation, and worker-count detection.
- OpenCL 1.2 infrastructure exists in `system/`, particularly for PLY mesh intersection acceleration. **The main renderer is CPU/pthread-based, not a fully GPU-rendered implementation.**

### Reproductibility and diagnostics
Scenes receive a random seed, which is included in the output filename. The default seed is time-based, but can be fixed at compile time with `RSEED`. Linux resource and `/proc` statistics are printed when the program exits.

## Samples

![Chess game](scenes/samples/chess.jpg)

![Stanford dragon](scenes/samples/glass_dragon_bm.jpg)

![Villarceau circles](scenes/samples/villarceau.jpg)
