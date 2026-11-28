# VulkanVisualizer

Simple 3D and 2D visualizer written in C++ and Vulkan.

## Description

The main goal of this project was to create a functioning Vulkan renderer without following any specific tutorial. I wanted to better understand the core concepts, explore the API's newer features and try out relevant external tools. In addition to that, I wanted to create something that might be useful in my other projects, either for visualization or debugging, so I settled on a simple visualizer. This serves as a stepping stone for my future Vulkan projects.

### Visualizer overview

The visualizer is represented by a standalone class that provides a simple API. Once it is instantiated, a simple while loop can be constructed. In it, the draw calls can be issued. The simplest draw call provided is a *DrawTriangle()*, but more complicated ones like *DrawSphere()*, *DrawLineSegment*, *DrawArrow()*, ... are available as well. Each one of these needs to be supplied with coordinates, color and a shape specific configuration. Color includes an alpha component, so any drawn object can be made transparent. Lighting is handled by a [Phong reflection model](https://en.wikipedia.org/wiki/Phong_reflection_model) with a single configurable light source. Multisapling is also available. At the end of each frame, the enqueued objects are drawn and consumed, thus in the next frame they need to be enqueued again. There is no object persistence between adjacent frames. The visualizer also provides basic non-draw functionalities such as mouse and keyboard input handling, window mode selection (window, borderless fullscreen and exlusive fullscreen), time queries (delta and simulation time) and getters for things like window size. Lastly, the visualizer can be switched from a 3D to a 2D mode. The overall structure stays the same, except for some minor tweaks. The perspective projection is swaped for an orthographic one and an equivalent 2D API must be used instead.

The underlying implementation works in a following way: Each Vulkan concept (device, swapchain, buffer, ...) is wrapped into a self contained reusable class that owns and manages the raw resources. Each class also takes in a config structure(s), which further modifie(s) its functionality. The whole renderer is then built up from these objects during initialization. In the setup portion, a dedicated GPU with a mailbox presentation mode is preffered. If a dedicated transfer queue is available, then it is retrieved as well. Other fallback options can be used instead if the preferred ones aren't available. For the rendering setup, pipelines are constructed using a simple pipeline builder. Shaders are compiled at runtime using Shaderc and VMA is used for memory allocation. The render loop itself uses two frames in flight by default. To ensure that adjacent frames are independent, all triangles to be drawn are first transfered to the GPU, then rendered. Opaque triangles are transferred unchanged, transparent triangles on the other hand are stored and sorted on the CPU beforehand. Both occupy the same buffer. If a transfer queue is available, it is used to facilitate the transfer, otherwise the graphics queue is used instead. The rendering then consists of an opaque and a transparent render pass. Every object that the API provides is deconstructed into individual triangles, no instanced draw is implemented.

### What was used

- [GLFW](https://www.glfw.org) - window handling
- Vulkan 1.3 - mainly for dynamic rendering
- Dynamic Vulkan loading
- Hpp headers - without RAII
- Usage and synchronization of multiple queues (transfer + graphics)
- [Shaderc](https://github.com/google/shaderc) - shader compilation
- [VMA](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) - memory allocation/management
- [RenderDoc](https://renderdoc.org) and [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems) - rendering analysis
- C++ 23
- Error handling using exceptions
- Constexpr generation of objects to draw

### What was considered

- [Dear ImGui](https://github.com/ocornut/imgui) - GUI library
- Order Independent Transparency - linked list sorting on GPU
- Synchronization2 - mainly timeline semaphores
- VK_EXT_shader_object - pipeline replacement
- Slang - GLSL replacement
- Modern resource-binding model - descriptor indexing, buffer bevice address and descriptor buffers
- Compilation on different platforms - Linux, Android

### Showcase

#### 3D Mode
![3D Mode](3DDemo.png)

#### 2D Mode
![2D Mode](2DDemo.png)

## Requirements

- **OS:** Windows (MSVC / Visual Studio 2026 recommended)
- **CMake:** 3.10 or higher
- **Dependencies:**
	- [Vulkan SDK](https://lunarg.com) (includes ShaderC and VMA)
	- [GLFW](https://glfw.org)
	- [GLM](https://github.com)

## How to Build & Run
1. Clone this repository.
2. Open **CMake GUI**:
   * Set **Where is the source code** to the cloned repository folder.
   * Set **Where to build the binaries** to a `build/` subfolder inside it.
3. Click **Configure** (select Visual Studio 2026 as the generator).
4. Set the following cache variables to match your local installation paths:
   * `GLFW_PATH`: Folder containing GLFW's `include` and `lib` subfolders.
   * `GLM_PATH`: Folder containing GLM's headers.
   * `VULKAN_PATH`: Path to your Vulkan SDK installation (e.g., `C:/VulkanSDK/1.x.xxx.x`).
5. Click **Configure** again, then click **Generate**.
6. Click **Open Project** to launch Visual Studio, set `VulkanVisualizer` as the startup project, and press **F5** to build and run.

## Authors

Ing. Tomáš Jarůšek \[[LinkedIn](https://www.linkedin.com/in/tomáš-jarůšek-7a765284)\]

## License

This project is licensed under the GNU GPLv3 License - see the LICENSE.md file for details.
