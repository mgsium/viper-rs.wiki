## Contents
   1. [Installation](#installation)
   2. [Basic Commands](#basic-commands)
<!--   3. [Version Management](#version-management)
   4. [Repositories](#repositories) -->

## Installation

viper-rs is available on crates.io as a cargo package.

The latest version of viper-rs can be installed as follows:
```shell
$ cargo install viper
```

Or, for a specific version:
```shell
$ cargo install viper --version=0.3.0
```

For more installation options see [The Cargo Book](https://doc.rust-lang.org/cargo/commands/cargo-install.html).

Alternatively, viper-rs is available as an executable compiled for x64 Windows systems as a Github release. See [Releases](https://github.com/mgsium/viper-rs/releases).

(Note: Github release compilations may not be as frequently updated as the crates.io package. Install via cargo for the most recent version.)

## Basic Commands

viper-rs provides two methods of creating a project:
   * Standalone Project
   * Build from Template

#### Standalone Project
A standalone project is initialized via the `new` subcommand. The simplest method to create a project is to simply pass the project name as the sole argument to `viper new`.

```shell
$ viper new "TestProject"   # Creates an empty project directory ./TestProject
```

You will be prompted for git initialization after the project components have been created. To disable this, pass the `--no-git` flag

During the creation of any project, a new entry is added to `~/.viper/.record.json` by default. To disable this functionality, pass the -n option. 

Run `viper list --projects` to view indexed projects.

```shell
$ viper list --projects

+---+-------------+-------------------------------------------+
| # | Name        | Directory                                 |
+---+-------------+-------------------------------------------+
| 0 | TestProject | C:\path\to\project\
+---+-------------+-------------------------------------------+
```

#### Build from Template
Alternatively, a project can be built from an abstract template. The template-project model is based on object-orientation, using abstract templates with a pre-configured project structure and boilerplate code from which project instances can be created.

Templating automates repeatable tasks in a customizable format which saves time and simplifies the initial project setup (see [Home](Home) for an example.)

The above example can be created in the following way.

```shell
$ viper template "TestProjectTemplate"
$ viper build "./TestProjectTemplate" "TestProject"
```

Note that in this example, it is preferable to use the standalone option. However, with more options the advantage of templating is clearer.

One initial setup is required:
```shell
$ viper template "StatisticsTemplate" -e -f -m="plotly" -m="numpy" # Initial setup for a statistical application
# -e Create Virtual Environment
# -f Freeze modules with pip. 
# -m=<module_name> Add the latest version of the specified module to requirements.txt
```

All additional instances can be built atop this basic structure:
```shell
$ viper build "StatisticsTemplate" "StatisticsProjectOne"
```