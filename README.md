# VulkanVisualizer

Simple 3D and 2D visualizer written in C++ and Vulkan.

## Description

The main goal of this project was to create a functional Vulkan renderer without following any specific tutorial. I wanted to gain a better understanding of the core concepts, explore the API's newer features, and try out relevant external tools. Additionally, I wanted to create something that could be useful in my other projects, either for visualization or debugging. That's why I settled on a simple visualizer. It also serves as a stepping stone for my future Vulkan projects.

### Visualizer overview

The visualizer is implemented as a standalone class that provides a simple API. Once instantiated, a simple while loop can be constructed. Draw calls can then be issued inside the loop. The simplest available draw call is *DrawTriangle()*, but more complex ones, such as *DrawSphere()*, *DrawLineSegment*, and *DrawArrow()*, are available as well. Each of these draw calls requires coordinates, a color, and a shape-specific configuration. Each color includes an alpha component, allowing any drawn object to be made transparent. Lighting is handled using the [Phong reflection model](https://en.wikipedia.org/wiki/Phong_reflection_model), with a single configurable light source. Multisampling is also supported. At the end of each frame, all enqueued objects are drawn and consumed. Therefore, they need to be enqueued again in the next frame. Objects are not persisted between consecutive frames. The visualizer also provides basic functionality beyond drawing, such as mouse and keyboard input handling, window mode selection (windowed, borderless fullscreen, and exclusive fullscreen), time queries (delta time and simulation time), and getters for values such as window size. Lastly, the visualizer can also be switched between 3D and 2D modes. The overall structure stays the same, except for some minor tweaks. The perspective projection is replaced with an orthographic one, and the corresponding 2D API must be used instead.

The underlying implementation works as follows: Each Vulkan concept (device, swapchain, buffer, etc.) is wrapped in a self-contained, reusable class that owns and manages the underlying resources. Each class also takes one or more configuration structures, which further modify its functionality. The entire renderer is then built from these objects during initialization. During setup, a dedicated GPU and the mailbox presentation mode are preferred. If a dedicated transfer queue is available, it is retrieved as well. Other fallback options can be used instead if the preferred ones aren't available. For the rendering setup, pipelines are constructed using a simple pipeline builder. Shaders are compiled at runtime using Shaderc, while VMA handles memory allocation. The render loop itself uses two frames in flight by default. To ensure that consecutive frames are independent, all triangles to be drawn are first transferred to the GPU and then rendered. Opaque triangles are transferred unchanged, whereas transparent triangles are stored and sorted on the CPU beforehand. Both occupy the same buffer. If a transfer queue is available, it is used to facilitate the transfer. Otherwise, the graphics queue is used instead. Rendering then consists of two passes: an opaque pass and a transparent pass. Every object provided by the API is decomposed into individual triangles. Instanced drawing is not implemented.

### What was used

- [GLFW](https://www.glfw.org) - window handling
- Vulkan 1.3 - mainly for dynamic rendering
- Dynamic Vulkan loading
- Vulkan-Hpp headers
- Usage and synchronization of multiple queues (transfer and graphics)
- [Shaderc](https://github.com/google/shaderc) - shader compilation
- [VMA](https://github.com/GPUOpen-LibrariesAndSDKs/VulkanMemoryAllocator) - memory allocation and management
- [RenderDoc](https://renderdoc.org) and [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems) - rendering analysis
- C++23
- Error handling using exceptions
- Compile-time generation of objects to draw using *constexpr*

### What was considered

- [Dear ImGui](https://github.com/ocornut/imgui) - GUI library
- Order-independent transparency - linked-list sorting on the GPU
- Synchronization2 - mainly for timeline semaphores
- VK_EXT_shader_object - pipeline replacement
- Slang - an alternative to GLSL
- Modern resource-binding model - descriptor indexing, buffer device address, and descriptor buffers
- Cross-platform compilation - Linux and Android

### Showcase

#### 3D Mode
![3D Mode](3DDemo.png)

#### 2D Mode
![2D Mode](2DDemo.png)

#### Octree Video
[![Octree](Octree.png)](https://www.youtube.com/watch?v=oLElp-Geyj0)

## Requirements

- **OS:** Windows (MSVC with Visual Studio 2026 recommended)
- **CMake:** 3.10 or higher
- **Dependencies:**
	- [Vulkan SDK](https://lunarg.com) (includes Shaderc and VMA)
	- [GLFW](https://glfw.org)
	- [GLM](https://github.com)

## How to Build & Run
1. Clone this repository.
2. Open **CMake GUI**:
   * Set **Where is the source code** to the cloned repository's directory.
   * Set **Where to build the binaries** to a `build/` subfolder inside the repository.
3. Click **Configure** (select Visual Studio 2026 as the generator).
4. Set the following cache variables to match your local installation paths:
   * `GLFW_PATH`: Folder containing GLFW's `include` and `lib` subfolders.
   * `GLM_PATH`: Folder containing GLM's headers.
   * `VULKAN_PATH`: Path to your Vulkan SDK installation (e.g., `C:/VulkanSDK/1.x.xxx.x`).
5. Click **Configure** again, then click **Generate**.
6. Click **Open Project** to launch Visual Studio. Set `VulkanVisualizer` as the startup project, and press **F5** to build and run the application.

## Author

Ing. Tomáš Jarůšek \[[LinkedIn](https://www.linkedin.com/in/tomáš-jarůšek-7a765284)\]

## License

This project is licensed under the GNU GPLv3 License - see the LICENSE.md file for details.
