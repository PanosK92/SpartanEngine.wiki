1. [Download](https://visualstudio.microsoft.com/) and install the latest **Visual Studio 2026**.  
   Make sure to select the **Desktop development with C++** workload.

2. [Download](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) and install the latest **Windows SDK**.

3. [Download](https://www.python.org/downloads/) and install **Python**.

4. At the root directory you will find a single Python script called  
   `generate_project_files.py`

   This script is interactive and lets you choose what to generate, such as:
   - Vulkan for Windows
   - D3D12 for Windows
   - Vulkan for Linux
   - Other supported configurations

   **Warning:**  
   The D3D12 backend is still under active development and does not render yet. Generate it only if you plan to contribute or experiment.
   Same goes for the linux build, it can compile, boot up and render the editor, use it only if you want to help finish it.

   ![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_1.png)

5. Run `generate_project_files.py` and follow the on-screen prompts.

   ![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_2.png)

6. Once the script finishes, a **Visual Studio 2026** solution will appear in the root directory.

   ![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_3.png)

7. Open the generated solution in Visual Studio and build the engine.
