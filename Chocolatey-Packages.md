This repository contains the source code for the [Chocolatey](https://chocolatey.org) packages supporting the following analysis environment projects:
* [FLARE VM](https://github.com/mandiant/flare-vm)
* [CommandoVM](https://github.com/mandiant/commando-vm)

Read Chocolatey documentation to learn about [what Chocolatey packages are](https://docs.chocolatey.org/en-us/getting-started#what-are-chocolatey-packages) and about the [general package creation proces](https://docs.chocolatey.org/en-us/create/create-packages).

Packages consist of three main files:
1. `.nuspec` - package description in XML format
2. `chocolateyinstall.ps1` - PowerShell script to install a package
3. `chocolateyuninstall.ps1` - PowerShell script to uninstall a package


# `common.vm` dependency
All packages should depend on the package `common.vm` and import its module `vm.common` near the top of the code via:

> Import-Module vm.common -Force -DisableNameChecking

[vm.common/vm.common.psm1](https://github.com/mandiant/VM-packages/blob/main/packages/common.vm/tools/vm.common/vm.common.psm1) defines functions that start with `VM-` to reuse code among packages and make package creation easier. The `VM-` functions muss be used when possible. Other code structure and variables names should be kept similar to the one in the existent `VM-` functions and packages.

## Script to Generate Package Templates

In order to use the `VM-` functions and keep the code consistent, use the package template generation script [create_package_template.py](https://github.com/mandiant/VM-Packages/blob/main/scripts/utils/create_package_template.py). The script can automate the creating of many package types and provides an initial file setup for the rest. Use the following command to get more information about usage and available options:
```
python3 scripts/utils/create_package_template.py  --help
```
## Error Handling
Package installers should set their error preferences to `Stop` when possible to ensure Chocolatey is notified of errors and that the packaged failed to install. This should be the first line of an installer (e.g., `chocolateyinstall.ps1`):

```PowerShell
$ErrorActionPreference = 'Stop'
```

Where possible, leverage the function `VM-Assert-Path` to assert specific paths exist in order to fail the package as quickly as possible. For instance, after downloading a tool check that the file path to the tool exists:

```PowerShell
# Download and unzip
$url = "https://github.com/mandiant/capa/releases/download/v1.6.3/capa-v1.6.3-windows.zip"
$checksum = "00e8d32941b3a1a58a164efc38826099fd70856156762647c4bbd9e946e41606"
$packageArgs = @{
  packageName   = ${Env:ChocolateyPackageName}
  unzipLocation = $toolDir
  url           = $url
  checksum      = $checksum
  checksumType  = 'sha256'
}
Install-ChocolateyZipPackage @packageArgs
VM-Assert-Path (Join-Path $toolDir "capa.exe")
```

If joining a path via `Join-Path` that you expect to immediately exist, suffix it with `-Resolve` to have PowerShell check to see if the path exists and throw an error if it doesn't. For example:

```PowerShell
$toolDir = Join-Path ${Env:RAW_TOOLS_DIR} 'x64dbg\release' -Resolve
```

Additionally, check for a few expected files to ensure installation succeeded. For example:

```PowerShell
# Check for a few expected files to ensure installation succeeded
Join-Path $toolDir 'x64dbgpy.h' -Resolve | Out-Null

# -OR-

VM-Assert-Path (Join-Path $toolDir 'x64dbgpy.h')
```

# Uninstalling is Best Effort
When uninstalling a package we do our best effort to remove everything related to the package. But this is not always possible (at least not in an easy way). Because of that, the uninstall shouldn't fail if any of the steps fail. This should be the first line of an uninstaller (e.g., `chocolateyuninstall.ps1`):

```PowerShell
$ErrorActionPreference = 'Continue'
```

