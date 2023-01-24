This section describes implementation

# Databases

## Resources database

### Tables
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
Bibliography table : RESOURCE-NAME - RESOURCE-TYPE - PATH-TO-BIB 
```
Where resource type in graphics table is one from ``PNG | JPG | TIKZ `` and is one from ``SRC | REF `` in bibliography table.

__References tables__ consists of all references of some resource type to given note. Key is always a note ID (from notes database) and value is a ``#``-separated list of resources names. 

### Implementation
Current implementation is done via Berkley's DB and it's Lua bindings LuaDB

#### General
``resources.lua``  - module for resource management. It is provides general framework for working with resources

``types`` - table of possible resources types.  
``resourceSelect(type)`` - given resource name as string  returns corresponding resource object

Preparations:
- ``resourceInitialize()`` - iterates over all resources types and runs ``type.initialize()`` for each of them.
- ``resourceFinalize()``   - iterates over all resources types and runs ``type.finalize()`` for each of them.
Initializing and finalizing methods are useful e.g. for bibliography. Basically, initialization starts right after ``\begin{document}`` of body and finalizing right before ``\end{document}``. 

Interactions with database:
- ``resourceFind(name, type)``     - returns ``select(type).find(name)``.
- ``resourceLoad(name, type)``     - returns ``select(type).load(name)``. 
- ``resourceRegister(name, type)`` - returns ``select(type).register(name)``.  

``find`` is used basically for note validation. ``register`` command creates transaction to db that registers usage of the given resource and ``load`` marks that this resource should be loaded into note (e.g. for graphics this mean that corresponding image will be placed in building folder)

__Note:__ ``load`` function __does not call__ ``register`` function. This useful in case you want use resource silent, without creating database entry. For example, if you writing note about graphs and want add some example, you should done this without registering resource, because this connection is not essential: it does not matter if image will be $K_5$ or cycle $C_8$. On other side if you proving some properties of $K_5$ graph (such as [Kuratowski's theorem](https://en.wikipedia.org/wiki/Kuratowski%27s_theorem)), you of course should register usage of the $K_5$ graph's image.

There some TeX wrappers for runing such commands:

```
\ResourceRegister{resource_type}{resource_name}
```
This just runs ``resourceRegister``.

```
\ResourceLoad[\resource_cs]{resource_type}{resource_name}
```  
It binds ``\resource_cs`` to __result__ of the ``\directlua{resourceLoad(resource_name, resource_type)}``. 

Also, for resources I use, I wrote additional wrappers; They are described below.


#### Graphics
``graphics.lua``:
- ``initialize()`` - does nothing  
- ``finalize()``   - does nothing  
- ``find(name)``     - finds resource ``name`` table.  
- ``register(name)`` - register usage of resource ``name`` and prepares transaction.
- ``load(name)``     - returns path to image.

___High level___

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

__Note:__ all macroses above will scale your image to fit in given size. Also they will __register usage__ - to avoid registering use starred version of command, e.g. ``\Graphics*``

___Low level___  
There is nothing. Just use 
```
\ResourceLoad{\PathToImage}{\GraphicsResource}{name}
``` 
that will declare ``\PathToImage`` command which just a path to loaded image.
 
__ToDo__:
- Specify auto-scaling details

### Bibliography
``bibliography.lua``:
- ``initialize()`` - does nothing  
- ``finalize()``   - puts bibliography for sources and for references
- ``find(name)``     - finds resource ``name`` in resources table.  
- ``register(name)`` - register ``name`` and prepares transaction .  
- ``load(name)``     - returns path to ``.bib`` file


___High level___  

```
\source{sourcename}
```
```
\cite{citename}
```

Add sources and references respectively. As with graphics, starred versions make silent usage.  


## Knowledges database

## Notes database