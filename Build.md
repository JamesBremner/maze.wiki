# VSCODE

There is a VSCODE workspace at `maze\build\.vscode\maze.code-workspace`

# MAKEFILE

If you do not use VSCODE, you can use the makefile at `maze\src\makefile.mk`

# CODEBLOCKS

There is a codeblocks project file at `maze\build\codeblocks\maze.cbp`  **I no longer support this.**  AFAIK this still works/

# DEPENDENCIES

##  BOOST

I use v1.72.  If you want to use a different version, or have installed it somewhere different, then edit this line in the makefile

`BOOSTLIB = -L../../boost/boost1_72/lib -lboost_program_options-mgw82-mt-x64-1_72`

## WINDEX

This is a C++ wrapper around the WINDOWS API.  You need to download it from https://github.com/JamesBremner/windex

## RAVEN-SET

Some utilities that you need to download from https://github.com/JamesBremner/raven-set