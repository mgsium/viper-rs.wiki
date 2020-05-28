# viper-rs

```text
 _   __(_)___  ___  _____      __________
| | / / / __ \/ _ \/ ___/_____/ ___/ ___/
| |/ / / /_/ /  __/ /  /_____/ /  (__  )
|___/_/ .___/\___/_/        /_/  /____/
     /_/
```

Welcome to the viper-rs wiki!

By Musab Guma'a (mgsium)  
Github: https://github.com/mgsium  
Sourcerer.io: https://sourcerer.io/mgsium  

Crates.io page : https://crates.io/crates/viper  
Lib.rs page : https://lib.rs/crates/viper

###### Disclaimer
The core components of viper-rs are still under development, so bugs may be frequent. Feel free to report new bugs on the Issues tab of the project repository; otherwise, check existing issues and see the _Troubleshooting_ tab of this wiki. 

### What is viper-rs?

Viper-rs is a lightweight command line tool for streamlining software development file management. The basic components of viper consist of JSON objects in one of two categories: _Templates_ and _Projects_. 

Templates specify the underlying directory structure independent from a project instance using the _config_ attribute. Projects hold instance-specific information and can be built from templates, or using the inline subcommand _new_. Both templates an objects are stored within _.record.json_ in the _.viper_ directory in the home page of the current user; use _viper new_ to list the contents of this file.

The use of templates simplifies the creation of commonly used project structures into a simple command.

Before:
```shell
$  python -m venv "TestProject"                     # Create virtual environment
$  cd TestProject                                      
$  touch main.py                                    # Initialize main.py
$  pip freeze > requirements.txt                    # freeze installed modules
$  echo "matplotlib==3.2.1" >> requirements.txt     # Add additional requirements
$  git init                                         # Initialize Git Environment
```

After:
```shell
$  viper template "TestProjectTemplate" -e -f -m="matplotlib" 
$  viper build "./TestProjectTemplate.json" "TestProject"
```
(Note: Git initialization for projects created through _viper build_ and _viper new_ is specified via a prompt.)

The above commands saves the template _TestProjectTemplate_ and the project _TestProject_ into _.record.json_. Running _viper list_ gives the following:
```shell
$  viper list -v # -v => verbose

Listing Templates...
+---+---------------------+------------------------------------+
| # | Name                | Template Object                    |
+---+---------------------+------------------------------------+
| 0 | TestProjectTemplate | {                                  |
|   |                     |     "name": "TestProjectTemplate", |
|   |                     |     "language": "python",          |
|   |                     |     "config": {                    |
|   |                     |         "modules": [               |
|   |                     |             "plotly"               |
|   |                     |         ],                         |
|   |                     |         "env": true,               |
|   |                     |         "freeze": true,            |
|   |                     |         "freeze3": false           |
|   |                     |     }                              |
|   |                     | }                                  |
+---+---------------------+------------------------------------+

Listing Projects...
+---+-------------+----------------------+---------------------+
| # | Name        | Directory            | Template            |
+---+-------------+----------------------+---------------------+
| 0 | TestProject | C:\Users\User\.viper | TestProjectTemplate |
+---+-------------+----------------------+---------------------+
```