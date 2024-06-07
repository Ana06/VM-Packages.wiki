This repository contains the source code for the [Chocolatey](https://chocolatey.org) packages supporting the following analysis environment projects:
* [FLARE VM](https://github.com/mandiant/flare-vm)
* [CommandoVM](https://github.com/mandiant/commando-vm)

Read Chocolatey documentation to learn about [what Chocolatey packages are](https://docs.chocolatey.org/en-us/getting-started#what-are-chocolatey-packages) and about the [general package creation proces](https://docs.chocolatey.org/en-us/create/create-packages).

Packages consist of three main files:
1. `.nuspec` - package description in XML format
2. `chocolateyinstall.ps1` - PowerShell script to install a package
3. `chocolateyuninstall.ps1` - PowerShell script to uninstall a package

# Package Structure
Packages consist of:

1. Tool directory with the naming convention `toolname.vm` or `tool-name.vm`
2. Within this directory:
    1. A [nuspec file](#nuspec) named as the tool directory with the `.nuspec` extension pre-prended (`toolname.vm.nuspec` or `tool-name.vm.nuspec`)
    2. A directory named `tools`
3. Within the `tools` directory:
    1. A file named `chocolateyinstall.ps1`
    2. A file named `chocolateyuninstall.ps1`

Below is an overview of what each file is for:
- [nuspec file](#nuspec) contains metadata about the tool your package will download and install
- `chocolateyinstall.ps1` contains the instructions for how to download and install your tool
- `chocolateyuninstall.ps1` contains the instructions for how to uninstall your tool

A tool package should use directories and files using all lowercase names.

The following section documents the structure of the [nuspec file](#nuspec) file. Check also the [[Coding Conventions]] page.

# nuspec
## Template
```
<?xml version="1.0" encoding="utf-8"?>
<package xmlns="http://schemas.microsoft.com/packaging/2015/06/nuspec.xsd">
  <metadata>
    <id>application-name.vm</id>
    <version>0.0.0</version>
    <description>short description</description>
    <authors>Author1, Author2</authors>
    <dependencies>
      <dependency id="common.vm" />
    </dependencies>
  </metadata>
</package>
```

## Fields
Our packages are expected to be installed automatically by a script, so simplicity and maintainability are more important than providing detailed information in the `.nuspec` file.
Because of that, the `.nuspec` file must only contain the fields below:
- id
- version
- description
- authors
- dependencies

### id
The `id` should have the following format: `toolName.vm`

### version
#### Non-metapackages
For packages that install tools via URLs and use three or fewer version segments, use the tool's version string. For tools that use four version segments, use the tool's version segments one through three and the current date in the format `YYYYMMDD` for the fourth segment.

For example:
```
2.1 -> 2.1
2.1.3 -> 2.1.3
2.1.3.4 -> 2.1.3.20220221
```

**What if there is no clear version?**

- If the tool/code does NOT specify a version, use the scheme `0.0.0.YYYYMMDD` until a version is specified/made obvious by the tool's creator/maintainer.

**When do I update the a package's version string?**

**The version needs to be increased every time you modify an existing package.** For example, if you fix a bug in a package, you need to update the nuspec version string. Our guidance is to add the current date to the 4th segment using the format `YYYYMMDD`. For example, `1.6.2` becomes `1.6.2.20220113` and `3.02` becomes `3.02.0.20220113`. If the date is already in the 4th segment, you can increment it to the next day (e.g., `20220113` -> `20220114`) and when the PR is merged it should be good to go.

#### Metapackages
A `metapackage` is a package that installs and configures other packages via *dependencies*. For metapackages, use the version scheme `0.0.0.YYYYMMDD` (e.g., `0.0.0.20210521`) and only include metadata relevant to the metapackage itself in the `.nuspec` file -- nothing specific to the packages it installs (since there can be many).

**Version Exception!!**
- When a metapackage is named after and installs/configures a specific tool (for instance `cygwin.vm` that installs/configures `cygwin`) lock the dependency version (e.g., `version="[3.2.0]"`) and use the locked version as the metapackage's version. If the dependency's version uses the 4th segment (e.g., `version="[2.0.1.20210213]"`) update the metapackage's version to use the current date (YYYYMMDD) in the 4th segment (i.e., `<version>2.0.1.20220224</version>`). Additionally, when a change is made to a metapackage, always use the current date in the 4th segment.

### description
The description should be short and not include version specific details or other information that is likely to change in a future version.

### authors
Authors of the software comma separated.

### dependencies
`common.vm` should be included in the dependencies for every package. Fix all dependencies to avoid that an update breaks the package. For example:

```
<dependency id="notepadplusplus" version="[8.4.5]" />
```
