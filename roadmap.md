# Kohi Engine Roadmap 
The items in this list are not in any particular order. This list will be updated occasionally as development progresses.

## Engine general:
- official mac support
- mobile runtime support (android, IOS)
- (SIMD)
- dynamic arrays (marked as TODO because I want to revisit)
- stack, queue, ring, pool, bst
- logger (MT, channels)
- particles
- input (mobile)
- input (gamepad support)
- string library (kstring structure)
- pool allocator
- systems manager (plus 'system' interface which all systems should match)
- threads
- job system
- resource system
  - todo loaders: bitmap font, system font, scene
- binary file format for textures (with converter)
- resource hot reload
- ECS
- Scene/Level
  - File format/load/save
- prefabs
- Raycasting
- Object Picking
- Gizmos (might fall under UI?)
- world editor
- AUDIO
- PHYSICS
- networking?
- profiling
- proper editor and 'runtime' binaries (replace testbed)
- game/editor logic library (dll/.so) hot reload
- keymaps/keybindings
- kvars (configurable 'global' settings)
- engine configuration
- timeline system
- skeletal animation system
- terrain
- skybox/skysphere

## Renderer:
- DirectX/OpenGL/Metal? backend support
- renderable texture support
- geometry generation (2d and 3d, e.g. cube, cylinder, etc.)
- multiple renderpass support
- configurable renderpasses (and framebuffers/use renderable textures)
- advanced materials
- PBR
- multithreading support (Vulkan/D3D12)
- batch rendering (2d and 3d)
- shadow maps

## UI: (separated section because number of controls)
- UI system
- Layering
- UI file format
- Load/Save UIs
- UI Editor
- control focus (tab order?)
- docking
- drag and drop support
 - UI Controls (one of the few engine-level areas that uses OOP):
  * Base control - all controls come from this
  * panel
  * image box
  * viewport control (world/scenes will be switched to use these as render targets)
  * text control (system and bitmap font)
  * rich text control (system text w/ multicolour, bold/italic, etc. and bitmap text with multicolour only)
  * button
  * checkbox
  * radio buttons
  * tabs
  * windows/modals (complete with resize, min/max/restore, open/close, etc.)
  * resizable multi-panels
  * scrollbar
  * scroll container
  * textbox/textarea

## Other items:
- Documentation
- Auto-Generated code documentation.
  - Requires that entire codebase be gone over and commented.


## Done/Implemented Features
- clock
- event system
- platform layer
- cross-platform (desktop, Windows/Linux/Mac*) - mac is unofficial
- testing framework
- math library (vector math, etc)
- hashtable
- freelists, plus use of them in buffers
- input (desktop)
- linear allocator
- dynamic allocator (variable-size allocations)
- resource system
  - loaders: binary, text, image, material
- renderer front/backend architecture scaffolding
- Vulkan backend support
- textures
- geometry
- materials
- Phong lighting model
- Spec maps
- normal maps