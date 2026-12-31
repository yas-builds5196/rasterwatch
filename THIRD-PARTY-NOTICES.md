# Third-party notices

Rasterwatch itself is closed source (see [LICENSE](LICENSE)). The components below stay under their own licences, and nothing in ours limits the rights that those give. This file lists the third-party components it uses and their terms.

A release carries the licence texts of all packages, and this list as an SBOM (SPDX), in its folder `licenses`.

## Shipped with the app or CLI

The packages that a release contains.

| Package | Version | License |
|---|---|---|
| `Microsoft.NETCore.App.Runtime.win-*` | that of the .NET SDK | MIT |
| `Microsoft.Web.WebView2` | 1.0.3719.77 | BSD-3-Clause |
| `Microsoft.Windows.SDK.NET.Ref` | that of the .NET SDK | Windows SDK terms, https://aka.ms/WinSDKLicenseURL |
| `Microsoft.WindowsAppSDK.Foundation` | 2.7.2 | Microsoft Software License Terms (text in the package) |
| `Microsoft.WindowsAppSDK.InteractiveExperiences` | 2.7.2 | Microsoft Software License Terms (text in the package) |
| `Microsoft.WindowsAppSDK.WinUI` | 2.7.2 | Microsoft Software License Terms (text in the package) |
| `System.CommandLine` | 3.0.1 | MIT |

What they are for:

| Component | Version | License | Used for | Notes |
|---|---|---|---|---|
| .NET runtime and base class libraries | 10.0.x | MIT; on Windows `coreclr.dll` and `Microsoft.DiaSymReader.Native.*.dll` come under the .NET Library License | Runtime (self-contained builds) | © .NET Foundation and contributors. https://github.com/dotnet/runtime. The two files are named in https://github.com/dotnet/core/blob/main/license-information-windows.md. [Their terms](https://dotnet.microsoft.com/en/dotnet_library_license.htm) allow passing them on inside an app, if its users accept terms that protect them (read on 2026-12-30); section 4 of our licence does that |
| Microsoft.WindowsAppSDK.WinUI, with Foundation and InteractiveExperiences (Windows App SDK) | 2.7.2 | Microsoft Software License Terms for the Windows App SDK; source repositories MIT | App UI (WinUI) | Section 3 of the terms allows passing on the files that the package puts next to an app which adds significant functionality. Users have to accept the terms for these files, so a release contains them and its read-me says so. https://github.com/microsoft/WindowsAppSDK |
| Microsoft.Web.WebView2 | 1.0.3719.77 | BSD-3-Clause | Nothing: WinUI refers to it | Comes with WinUI. The app shows no web content |
| Microsoft.Windows.SDK.NET.Ref | 10.0.26100.57 | Windows SDK terms; the C#/WinRT part is MIT | Calling Windows Runtime APIs from C# | The .NET SDK adds its two files, `Microsoft.Windows.SDK.NET.dll` and `WinRT.Runtime.dll`, to every app for this version of Windows. Microsoft's [REDIST list](https://learn.microsoft.com/en-us/legal/windows-sdk/redist) names both and allows passing them on unchanged as part of a program (read on 2026-12-30). https://github.com/microsoft/CsWinRT |
| PresentMon console program (`PresentMon-2.6.1-x64.exe`), x64 builds only | 2.6.1 | MIT | Measuring frame rates, only after the user asks for it | © 2017-2024 Intel Corporation. The unchanged file of the official release, signed by Intel and checked by its SHA-256. The licence text is in [LICENSES/MIT.txt](LICENSES/MIT.txt), and a copy travels with the program. Its project lists its own third-party parts, all MIT or BSD, in https://github.com/GameTechDev/PresentMon/blob/v2.6.1/THIRD_PARTY.txt; its project files name none of them for the console program, and the program shows no trace of them (reviewed on 2026-12-24) |
| cereal, inside the PresentMon console program | not stated | BSD-3-Clause | PresentMon uses it; this project does not | © 2013-2022 Randolph Voorhies, Shane Grant. Its symbols are in the program, although PresentMon's own list does not name it. The licence text is in [LICENSES/BSD-3-Clause.txt](LICENSES/BSD-3-Clause.txt). https://github.com/USCiLab/cereal |
| reflect, a header of the PresentMon sources | not stated | MIT | PresentMon uses it; this project does not | © 2024 Kris Jusiak. It works while compiling, and whether anything of it is left in the program is not known. The licence text is in [LICENSES/MIT.txt](LICENSES/MIT.txt). https://github.com/GameTechDev/PresentMon/blob/v2.6.1/IntelPresentMon/CommonUtilities/third/reflect.hpp |
| System.CommandLine | 3.0.1 | MIT | `gpum` argument parsing | © .NET Foundation and contributors. https://github.com/dotnet/command-line-api |

The app refers to the WinUI component of the Windows App SDK, not to the whole kit. Its parts for AI, machine learning, search and widgets are not used and not shipped.

## Loaded at run time from the installed driver (never bundled)

These libraries belong to the graphics driver on the user's PC. They are loaded by absolute path from System32 (or the vendor's documented folder) and never redistributed.

| Library | Interface | Terms of the interface | What Rasterwatch contains |
|---|---|---|---|
| `nvml.dll` | NVML | `nvml.h` has a royalty-free NVIDIA notice (disclaimer and U.S. Government clause) | Own declarations with facts from the header, none of its text. Its notice asks to be included with "any use of this source code", and none of that code is here, so it is not reproduced (read on 2026-12-24 in version 13.5.79, https://github.com/NVIDIA/go-nvml/blob/main/gen/nvml/nvml.h) |
| `nvapi64.dll` | NVAPI | MIT, © 2019-2026 NVIDIA CORPORATION & AFFILIATES. https://github.com/NVIDIA/nvapi | Own declarations and nine function IDs from `nvapi_interface.h` |
| `amdadlx64.dll` | ADLX v2.0 | MIT, © Advanced Micro Devices, Inc. https://github.com/GPUOpen-LibrariesAndSDKs/ADLX | Own declarations, with the function order of the headers |
| `ze_loader.dll` | Level Zero Sysman | MIT, © Intel Corporation. https://github.com/oneapi-src/level-zero | Own declarations |
| `ControlLib.dll` | IGCL | Intel Software License Agreement. Its conditions are about passing on Intel's files, and there are none here (reviewed on 2026-12-24) | Own declarations with facts from `igcl_api.h`. No Intel files |

Vulkan (`vulkan-1.dll`), OpenCL (`OpenCL.dll`) and DirectML are used the same way: what is installed is loaded from System32, nothing is shipped. The declarations are our own, written from the Khronos specifications (https://registry.khronos.org/) and Microsoft Learn. The order of Direct3D 12 interface methods and the video profile IDs were checked against the MIT-licensed https://github.com/microsoft/DirectX-Headers.

## Data

| Data | License | Where | Notes |
|---|---|---|---|
| PCI ID list, `data/pci.ids`, version 2026.12.20 | GPL-2.0-or-later or BSD-3-Clause; **used under BSD-3-Clause** | Embedded in the app and the CLI | © Martin Mares and Albert Pool. https://pci-ids.ucw.cz/. The licence text is in [LICENSES/BSD-3-Clause.txt](LICENSES/BSD-3-Clause.txt), and a copy travels with the program |
| GPU facts, `data/gpu-specs/` | Rasterwatch's own ([LICENSE](LICENSE)) | Embedded in the app and the CLI | The project's own collection. Each value names the vendor's page it was read from |
| Device IDs and product names in `data/gpu-specs/` | MIT | Embedded in the app and the CLI, as part of the GPU facts | Read from sources that the makers publish under the MIT license: https://github.com/intel/compute-runtime (`devices_base.inl`, © 2018-2026 Intel Corporation), https://github.com/NVIDIA/open-gpu-kernel-modules (`README.md`, © 2021 NVIDIA Corporation) and https://github.com/GPUOpen-Tools/device_info (© Advanced Micro Devices, Inc.). The licence text is in [LICENSES/MIT.txt](LICENSES/MIT.txt), and a copy travels with the program |
