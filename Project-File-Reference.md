# `copper.toml` Reference

Copper uses a single configuration file named `copper.toml` to define how your C/C++ project is structured and built. This file includes global project settings as well as per-unit (executable or library) configuration. This page describes all available options in that file. 

A Copper project consists of two main sections:
- **Project**: Global settings for the whole project
- **Unit**: One or more buildable units (executables, libraries, etc)

## About TOML

TOML (Tom's Obvious Minimal Language) is a configuration file format that's easy to read and write due to its simplicity and clear semantics. Copper uses this file format to define its project configuration.

You can learn more about TOML at the [official website](https://toml.io).

---

## Global Project Configuration

The project section defines settings that apply to the entire build, including compiler choice, default directories, and global flags. This is similar to defining a Solution in an IDE like Visual Studio.

| Field                       | Type                | Required | Default Value       | Description |
|-----------------------------|---------------------|----------|---------------------|-------------|
| `name`                      | `string`            | yes      | -                   | Name of the project |
| `language`                  | `"c"` / `"c++"`     | yes      | -                   | Primary language of the project |
| `compiler`                  | `string`            | yes      | -                   | Name of the compiler to use (`"gcc"`, `"msvc"`, etc) |
| `default_build_directory`   | `string`            | no       | `"build"`           | Base directory for all unit output |
| `default_binary_directory`  | `string`            | no       | `"bin"`             | Directory for final binaries (executables) |
| `default_library_directory` | `string`            | no       | `"lib"`             | Directory for static libraries |
| `default_object_directory`  | `string`            | no       | `"obj"`             | Directory for intermediate object files |
| `global_include_paths`      | `array of string`   | no       | -                   | Additional include paths shared across all units |
| `global_additional_compiler_args` | `string`      | no       | -                   | Global extra compiler flags |
| `Unit`                      | `array of object`   | yes      | -                   | List of project units (see below) |

### Example

```toml
[project]
name = "my_project"
language = "c++"
compiler = "g++"                                           # gcc can also be used for c++ projects
default_binary_directory = "binary"                        # overrides default "bin" name
global_include_paths = ["src/include"]
global_additional_compiler_args = "-Wall -Wextra"          # compiler warnings

[[unit]]
name = "core"
type = "static-library"
source = "src/core"                                        # directory of the unit's source code

[[unit]]
name = "app"
type = "binary"
source = "src/app"
include_paths = ["src/app/include"]                        # only the "app" unit will include these headers
additional_compiler_args = "-O2"                           # compiler optimisations
```

## Unit Configuration

Each [[Unit]] defines a build target — either a binary or a static library. Units are similar to projects in Visual Studio.


| Field                       | Type                        | Required | Default Value       | Description |
|-----------------------------|-----------------------------|----------|---------------------|-------------|
| name                        | string                      | yes      | -                   | Name of the unit (must be unique)
| type                        | "binary" / "static-library" | yes      | -                   | Type of target to build
| source                      | string                      | yes      | -                   | Path to the unit's source directory. All source files will be compiled from here
| output_directory            | string                      | no       | project default     | Overrides the default binary/library path for this unit
| intermediate_directory      | string                      | no       | project default     | Overrides the default object file path for this unit
| include_paths               | array of string             | no       | -                   | Additional include paths for this unit
| additional_compiler_args    | string                      | no       | -                   | Per-unit additional compiler flags

## Behavior Defaults: 

- If a unit omits `output_directory` or `intermediate_directory` Copper will generate the path using the project's set default values
- Unit-specific values for `include_paths` and `additional_compiler_args` are added on top of global values instead of replacing them
- All source files (`.c`, `.cpp`, etc) are automatically collected from the unit's source directory recursively

## Example project structure

```
my_project/
│
|-- copper.toml
|-- src/
|   |-- include/
│   |-- core/
|   |   |-- include/
│   │   |-- *.c
│   |-- app/
|   |   |-- include/
│       |-- *.c
|-- build/
    |-- bin/
    |-- lib/
    |-- obj/
```

---

Use this page as a reference while configuring your Copper-based projects. For practical setup guidance, see the Getting Started page.