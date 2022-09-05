If The Engine Simulator fails to start, and gives you an error message about missing DLL files, that probably means you're missing one or more of the required runtime libraries it depends on. See the following table for links to their installers.

| DLL file      | For everyone | For nVidia GPUs | For AMD GPUs | For Intel GPUs | Note |
|---------------|---------|-----------------|--------------|----------------|---|
| vulkan-1.dll  |         | [Update your GPU drivers](https://www.nvidia.com/Download/index.aspx) | [Update your GPU drivers](https://www.amd.com/en/support) | [Update your GPU drivers](https://www.intel.com/content/www/us/en/download-center/home.html) | The Engine Simulator does not _actually_ require Vulkan. If your GPU driver does not come with Vulkan support, you can simply [download the DLL from here](https://drive.google.com/file/d/1qYB4Z4i-F_cWTkhPzy2cwUMT94b2fpmw/view?usp=sharing).
| d3dx11_43.dll | [Install DirectX runtime](https://www.microsoft.com/en-us/download/details.aspx?id=35)
| vcrunetime140_1.dll | [Install Visual C++ runtime](https://docs.microsoft.com/en-US/cpp/windows/latest-supported-vc-redist)
