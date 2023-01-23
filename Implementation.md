This section describes implementation

# Databases

## Resources database

### Tables:
Tables database is key-value database with following tables:
 _Resources tables_.
    * _graphics table_;
    * _bibliography table_;
    * custom tables;
* _References tables_.
    * _graphics references;
    * _bibliography references;

__Resources tables__ may be organized arbitrary. The only requirement for them is that key always refers to the resource's name (hence, it is normal TeX string). Default tables organized as follows:

```
Graphics table     : RESOURCE-NAME - RESOURCE-TYPE - PATH-TO-IMAGE
Bibliography table : RESOURCE-NAME -  PATH-TO-BIB  -  SOURCE-PATH
```
Where resource path is one from ``PNG | JPG | TIKZ ``.

__References tables__ consists of all references of some resource type to given note. Key is always a note ID (from notes database) and value is a ``#``-separated list of resources names. 

### Implementation
Current implementation is done via Berkley's DB and it's Lua bindings LuaDB

``resources.lua``  - module for resource management.


#### Graphics
``graphics.lua``

High level framework:
```
\graphics[parameters]{image_name}
\graphics<Grid Description>{grid description}[parameters_1]{image_name_1}[parameters_2]{image_name_2}[...]{...}
``` 

### Bibliography
``bibliography.lua``

High level framework:
``\source{sourcename}``
``\cite{citename}

### Abstract Resources
``\ZettelRegisterResourceType{}``


## Knowledges database

## Notes database