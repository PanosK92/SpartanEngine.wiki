1. [Download](https://visualstudio.microsoft.com/) and install the ### **latest** Visual Studio.
2. [Download](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/) and install the latest Windows SDK.
3. [Download](https://www.python.org/downloads/) and install python.

3. At the root directory you will see 2 python scripts, both can generate a Visual Studio 2022 solution.
<br/>The difference between them is if the engine will compile with the Vulkan or D3D12 backend.
<br/>**Warning:** D3D12 is still under development and won't render, generate this solution only if you want to contribute.

![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_1.png)

4. Click one of the scripts and wait for a few seconds.

![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_2.png)

5. After the console window closes you should be seeing a Visual Studio solution.

![](https://raw.githubusercontent.com/PanosK92/SpartanEngine/master/.github/images/compile_3.png)

6. That's it, you can now open the Visual Studio solution and build the engine.