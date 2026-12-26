# BlackWhiteStylization
BlackWhiteStylization ShaderGraph by Unity

# Unity Version & Package Requirements
- Unity 2022.3.28f1 or later (tested on 2022.3.62f3)
- Universal Render Pipeline (`com.unity.render-pipelines.universal`)
- Input System (`com.unity.inputsystem` 1.19.0, Active Input Handling set to **Input System Package (New)**)

# Technical Overview
## URP Renderer Pipeline ([URP-HighFidelity-Renderer.asset](Assets/Settings/URP-HighFidelity-Renderer.asset))
- **SSAO**: Screen Space Ambient Occlusion.
- **RenderObjects**: Overrides the `Default` layer with [BWMat.mat](Assets/Materials/BWMat.mat) (`Event: 550`).
- **Outline Full-Screen Pass**: Injects [OutLine.mat](Assets/Materials/OutLine.mat) at `injectionPoint: 600` using color & depth/normal buffers.

## Black & White Halftone Shader ([BlackWhite.shadergraph](Assets/Shaders/BlackWhite.shadergraph))
- **Main Light & Shadows**: Custom function `MainLightData` samples URP main light direction, color, distance attenuation, and shadow attenuation (`TransformWorldToShadowCoord` + `GetMainLight`).
- **Cel Shading & Specular**: Stepped diffuse (`ShadowStep`, `MainColor`) and Blinn-Phong highlight (`Refelaction`).
- **45° Halftone Shadow Dots**: `Voronoi` (`AngleOffset = 0`, `CellDensity = DotDensity`, threshold `Density`) blending `ShadowColor` and `SubShadowColor`.
- **Dual Projection Modes (`UseScreenSpaceDots`)**:
  - `false` (default): **World-Space Triplanar UV** (`TriplanarPlanarUV` selects `zy` / `xz` / `xy` from `abs(WorldNormal)`), keeping dots locked in 3D space without camera swimming.
  - `true`: **Screen-Space UV** (`ScreenPosition` multiplied by `Screen.Width / Screen.Height` aspect ratio) for 1:1 circular manga screentone dots.

## Outline Shader ([OutlIneGraph.shadergraph](Assets/Shaders/OutlIneGraph.shadergraph))
- Full-screen edge detection driven by `NormalThrshold`, `ColorThrshold`, and `OutLineColor`.

# FreeFlyCamera Controls
When `Use Free Camera` is enabled on [FreeFlyCamera.cs](Assets/Scripts/FreeFlyCamera.cs):
- **Move**: `W` `A` `S` `D` or Arrow keys
- **Up / Down**: `Left Ctrl` / `C`
- **Boost Speed**: Hold `Left Shift`
- **Adjust Boost Speed**: Mouse Scroll Wheel
- **Look Around**: Mouse Movement
- **Toggle Free Camera**: `Esc`

# Character Model Link
[Character Model DownLoad Link](https://drive.google.com/drive/folders/1Zg5KdOmX3vepCqpgFWu6Z3QAZA8iE1ux?usp=drive_link) Under Toon Shader Graph Folder
