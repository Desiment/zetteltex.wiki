This section describes implementation

# Databases

## Resources database

### Tables:
Tables database is key-value database with following tables:
* _Resources tables_.
    * _graphics table_;
    * _bibliography table_;
    * custom tables;
* _References tables_.
    * _graphics references table_;
    * _bibliography references table_;
    * custom references tables;

__Resources tables__ may be organized arbitrary. The only requirement for them is that key always refers to the resource's name (hence, it is normal TeX string). Default tables organized as follows:

```
Graphics table     : RESOURCE-NAME - RESOURCE-TYPE - PATH-TO-IMAGE
Bibliography table : RESOURCE-NAME -  PATH-TO-BIB  -  SOURCE-PATH
```
Where resource path is one from ``PNG | JPG | TIKZ ``.

__References tables__ consists of all references of some resource type to given note. Key is always a note ID (from notes database) and value is a ``#``-separated list of resources names. 

### Implementation
Current implementation is done via Berkley's DB and it's Lua bindings LuaDB

#### General: Lua
``resources.lua``  - module for resource management. It is provides general framework for working with resources

``types`` - table of possible resources types.  
``resourceSelect(type)`` - given resource name as string  returns corresponding resource object

Preparations:
- ``resourceInitialize()`` - iterates over all resources types and runs ``type.initialize()`` for each of them.
- ``resourceFinalize()``   - iterates over all resources types and runs ``type.finalize()`` for each of them.

Interactions with database:
- ``resourceFind(name, type)``     - returns ``select(type).find(name)``.
- ``resourceLoad(name, type)``     - returns ``select(type).load(name)``. 
- ``resourceRegister(name, type)`` - returns ``select(type).register(name)``.  

#### General: TeX
``\ResourceLoad[resource cs]{resource type}{resource name}``

#### Graphics
``graphics.lua``:
- ``initialize()`` - does nothing  
- ``finalize()``   - does nothing  
- ``find(name)``     - finds resource ``name`` in resources table.  
- ``register(name)`` - register usage of resource ``name`` and prepares transaction.  
- ``load(name)``     - returns ``resourceFind(name)``

__High level__ stuff:

```
\Graphics[mode][parameters]{name}
```
Just puts graphical image with given parameters. Mode is a optional parameter of figure environment (``h!`` __by default__ ). 

For tikz images parameters is list of ``tikzpicture`` environment parameters.  
For JPG/PNG images parameters is list of ``\includegraphics`` command parameters.

```
\Wraphics[number of narrow lines]{placement}[overhang]{width}[parameters]{name}
```
Does same thing as ``\Graphics`` but with wrapped text.

```
\Graphics[mode](Grid Description)[parameters]{name}[...]{...}
``` 
Creates a grid of images in manner of ``\Graphics command``.  
Taken from [here](https://tex.stackexchange.com/questions/72902/how-can-i-define-a-new-command-with-variable-number-of-parameters).

Note that by default all macroses above will scale your image to fit in given size.

__Low level__ stuff:  
There is nothing. Just use ``\ResourceLoad{\PathToImage}{\GraphicsResource}{name}``, that will declare ``\PathToImage`` command which just a path to loaded image.
 
__ToDo__:
- Specify auto-scaling details

### Bibliography
``bibliography.lua``

High level framework:
``\source{sourcename}``
``\cite{citename}``

### Abstract Resources
``\ZettelRegisterResourceType{}``


## Knowledges database

## Notes database