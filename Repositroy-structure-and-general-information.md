# Repositroy structure and general information

## Repository structure ##
- ``assets/`` folder: just some resources and examples;
- ``plugin/`` folder: bunch of usefull plugins for some programms;
- ``tex/`` folder: all stuff for TeX and all TeX sources
    - folder ``template/``:   in this folder zetteltex's LaTeX class code is stored (and related lua code) with template ``.tex`` file;
    - folder ``resources/``:  in this folder vault stored it's resources such as tikz code, images and bibliography;
    - folder ``knowledges/``: in this folder files knowledge declarations is stored;
    - folder ``build/``:     this folder used by _compilator_ to build and store pdf's; 
- ``vault/`` folder: main working folder for zetteltex. It stores special ``.zk`` files, which describe notes;
    - folder ``database/``: folder for vault databases;
    - folder ``scripts/``:  folder for scripts and their configuration;

## Information: ##
- **Current status** — concept. 
- **Requirements**:
    - LuaLaTeX and bunch of LaTeX packages.
    - Python and some Python lemmatizer (depeneds on your working language).
    - [Optional] special dotfiles for better interaction.
- **ToDo-list**
    - IMPLEMENT IT