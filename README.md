# Direct3D 11 · Graphics programming studies

[한국어](README.ko.md) · [日本語ポートフォリオ](https://hato-1998.github.io/GGOResume/ja/)

A C++ and HLSL study of how a Win32 application moves from device setup to an interactive frame. The examples cover terrain editing, resource management and FBX processing.

## From a mouse click to an edited terrain mesh

The cursor gives a position in screen space. The terrain is a grid of triangles in world space. To connect the two, I used the viewport and projection to construct a viewing ray, then transformed it into world space with the inverse view matrix.

I tested the ray against the terrain triangles to identify the selected cell. After changing vertex heights and colors, I updated the vertex buffer so the next draw reflected the edit.

## Design notes in Korean

| Topic | What to look for |
| --- | --- |
| [Architecture](docs/01-architecture.md) | How the shared framework supports sample applications |
| [Runtime](docs/02-runtime.md) | Frame updates and resource management |
| [Terrain](docs/03-terrain.md) | Ray picking, grid cells and vertex updates |
| [FBX](docs/04-fbx.md) | How model data reaches the renderer |

This repository contains documentation. The [original graphics project](https://github.com/Hato-1998/3DProgamming) is separate.

[GitHub profile](https://github.com/Hato-1998/) · [spdhfh31@gmail.com](mailto:spdhfh31@gmail.com)
