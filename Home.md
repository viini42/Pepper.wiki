Welcome to the Pepper wiki!

# Renderer draft
Two sides

Renderer (API/platform agnostic)  â”‚  Render API (API/platform specific)
 * 2D/3D Renderer                 â”‚   * Render context
   - Forward, deferred, etc.      â”‚   * Swap chain
 * Scene graph                    â”‚   * Framebuffer
 * Sorting                        â”‚   * Vertex buffer
 * Culling                        â”‚   * Index Buffer
 * Materials                      â”‚   * Texture
 * LOD                            â”‚   * Shader
 * Animation                      â”‚   * States
 * Camera                         â”‚   * Pipelines
 * VFX                            â”‚   * Render passes
 * PostFX                         â”‚
 * Other things                   â”‚
   - (eg. reflections, occlusion) â”‚

Where do we start?
* We're going to start with OpenGL
  - Simplest, easiest API (although requires stronger design from our side)
* Step 1: build Render API
* Step 2: build Renderer
* Note: these steps have overlap and mostly aren't dependent
* After that we have a base to render anything we want
* In the future (TBD), we will implement other APIs

## Renderer2D

Renderer2D::DrawCircle(c,r)
Renderer2D::DrawRect(p,s,c,t)

-Batch rendering 100k sprits, 60 fps, with textures
