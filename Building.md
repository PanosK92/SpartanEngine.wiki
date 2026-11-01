Spartan builds on **Windows** (Vulkan and DirectX 12), **Linux** (Vulkan) and **macOS** (Metal 4).

## Windows

1. [Download](https://visualstudio.microsoft.com/) and install the latest **Visual Studio 2026**.  
   Make sure to select the **Desktop development with C++** workload.

2. [Download](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) and install the latest **Windows SDK**.

3. At the root directory you will find a single script:
   - **Windows:** `generate_project_files.bat`
   - **Linux and macOS:** `generate_project_files.sh`

   It's interactive and lets you choose what to generate:
   - Vulkan for Windows
   - D3D12 for Windows
   - Vulkan for Linux
   - Metal for macOS

   On first run it automatically downloads and extracts the precompiled third-party libraries (~hundreds of MB from Dropbox) and stages everything under `binaries/`. No Python, no `pip`, no extra tooling, the engine ships with `premake5.exe` and `7z.exe` and that's all that's needed.

   Vulkan is the primary Windows backend. DirectX 12 is also supported and can be selected when generating the project.

   **Note:**  
   The Linux build can compile, boot up and render the editor, use it only if you want to help finish it.

   ![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_1.png)

4. Run `generate_project_files.bat` (or `.sh` on Linux and macOS) and follow the on-screen prompts.

   ![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_2.png)

5. Once the script finishes, a **Visual Studio 2026** solution (`spartan.slnx`) will appear in the root directory.

   ![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_3.png)

6. Open the generated solution in Visual Studio and build the engine.

## Linux

```bash
tools/linux_dependencies.sh && ./generate_project_files.sh gmake vulkan && make config=release_x64
```

`tools/linux_dependencies.sh` builds the third-party libraries from source, so the first run takes a while. FreeImage and the Vulkan loader come from the system.

## macOS

Requires **macOS 26 or later on Apple silicon**, since the backend uses Metal 4.

1. Install **Xcode 26** from the App Store.

2. Install [Homebrew](https://brew.sh), then `brew install cmake ninja`.

3. Download and install the **Metal Shader Converter** from [developer.apple.com/metal/shader-converter](https://developer.apple.com/metal/shader-converter/) (requires a free Apple developer sign in). It converts the engine's HLSL shaders, compiled to DXIL, into Metal libraries.

4. From the root directory run:

   ```bash
   tools/macos_dependencies.sh && ./generate_project_files.sh xcode4 metal
   ```

   `tools/macos_dependencies.sh` builds the third-party libraries from source (SDL, Assimp, PhysX, DXC and others), so the first run takes a while. Libraries that are already built are skipped on later runs.

5. Open `spartan.xcworkspace` in Xcode and build. The executable, `spartan_metal`, is placed in `binaries/` next to `data/`, like on the other platforms.
