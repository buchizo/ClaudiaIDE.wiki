To install ClaudiaIDE, you need to either do so through the Visual Studio Extensions Management menu or by directly running the VSIX file.

## From the Visual Studio Extensions Management Menu

Search for `ClaudiaIDE` in the Visual Studio `Extensions` - `Manage Extensions` menu and install it.

## From the Visual Studio Marketplace

Download from the page corresponding to your Visual Studio version and run the VSIX file to install.

- Visual Studio 2019
  - https://marketplace.visualstudio.com/items?itemName=kbuchi.ClaudiaIDE2019
- Visual Studio 2022, Visual Studio 2026
  - https://marketplace.visualstudio.com/items?itemName=kbuchi.ClaudiaIDE

# Uninstall

Search for `ClaudiaIDE` in the Visual Studio `Extensions` - `Manage Extensions` menu and uninstall it.

# For old version

- This extension support some multiple versions Visual Studio, but it is not single VSIX/assembly file.

Visual Studio | support ClaudiaIDE
--|--
Visual Studio 2012 ~ 2015 | [1.28.6](https://github.com/buchizo/ClaudiaIDE/releases/tag/Release1.28.6)
Visual Studio 2017 | [2.2.19](https://github.com/buchizo/ClaudiaIDE/releases/tag/Release2.2.19)
Visual Studio 2019 | [2.2.19](https://github.com/buchizo/ClaudiaIDE/releases/tag/Release2.2.19) or [3.0.0.11](https://github.com/buchizo/ClaudiaIDE/releases/tag/Release3.0.0.11) or [3.0.1](https://github.com/buchizo/ClaudiaIDE/releases/tag/Release3.0.1)+
Visual Studio 2022 | [3.0.1](https://github.com/buchizo/ClaudiaIDE/releases/tag/Release3.0.1)+
Visual Studio 2026 | [3.0.1](https://github.com/buchizo/ClaudiaIDE/releases/tag/Release3.0.1)+

- After ver 3.0.1, I will single code maintenance that target to multiple Visual Studio versions. This mean build to some VSIX files as follows ClaudiaIDE.vsix (for VS2022) and ClaudiaIDE.16.vsix (for VS2019). If new Visual Studio major version (e.g. 18.x) release,  I'll add ClaudiaIDE17 (for VS2022). And ClaudiaIDE support version slide to new Visual Studio. (ClaudiaIDE's csproj support to always on latest Visual Studio)