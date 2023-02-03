This section describes implementation of ZettelTeX databases.

# Databases Interfaces:

This section describes inner interfaces of databases. ZettelTeX uses three databases:
* resources database;
* knowledge database;
* notes database;

Main database is the notes database: it describes links between your notes. In order to automatize creating some links, ZettelTeX uses knowledges: if you use knowledge that was defined (and, maybe, introduced) in note A inside note B, link ``Note A -> Note B`` will be created during the compilation. More details you can find in the page "Workflow: note linking".

Since one knowledge can have a lot of synonyms, ZettelTeX assigns each knowledge unique ID and stores synonyms information into knowledges database. There is a few nuances with scopes and namespaces, which you can find in the page "Workflow: knowledge management".

The last but not the least thing is a _resources_. Resource is an abstraction for... resources: images, bibliography and so on. Primary, I wanted to create system for easy external sources referencing, but than I realized that I can use same system for graphics, so I decided create an abstraction for these two things, which possibly can be extended for your own purposes. 
ToDo create links to workflow pages.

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
Bibliography table : RESOURCE-NAME - PATH-TO-BIB 
```
Where resource type in graphics table is one from ``PNG | JPG | TIKZ ``.

__References tables__ consists of all references of some resource type to given note. Key is always a note ID (from notes database) and value is a ``#``-separated list of resources names. 

### General
``resources.lua``  - module for resource management. It is provides general framework for working with resources

``types`` - table of possible resources types.  
``resourceSelect(type)`` - given resource name as string  returns corresponding resource object

Preparations:
- ``resourceInitialize()`` - iterates over all resources types and runs ``type.initialize()`` for each of them.
- ``resourceFinalize()``   - iterates over all resources types and runs ``type.finalize()`` for each of them.
Initializing and finalizing methods are useful e.g. for bibliography. Basically, initialization starts right after ``\begin{document}`` of body and finalizing right before ``\end{document}``. 

Interactions with database:
- ``resourceFind(name, type)``     - returns ``select(type).find(name)``.  
   ``find`` just checks if resource is presented in database and returns corresponding bool value.
- ``resourceRegister(name, type)`` - returns ``select(type).register(name)``.  
  ``register`` command prepares transaction to database: for each kind of resource it creates file
  ``$NOTENAME.$RESOURCENAME`` and stores all transactions here. Before pushing them to database user can verify all transactions manually. 
- ``resourceLoad(name, type)``     - returns ``select(type).load(name)``.  
   ``load`` marks that this resource should be loaded into note (e.g. for graphics this mean that corresponding image will be placed in building folder)

__Note:__ ``load`` function __does not call__ ``register`` function. This useful in case you want use resource silent, without creating database entry. For example, if you writing note about graphs and want add some example, you should done this without registering resource, because this connection is not essential: it does not matter if image will be $K_5$ or cycle $C_8$. On other side if you proving some properties of $K_5$ graph (such as [Kuratowski's theorem](https://en.wikipedia.org/wiki/Kuratowski%27s_theorem)), you of course should register usage of the $K_5$ graph's image.

There some TeX wrappers for running such commands:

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
- ``load(name)``   - returns path to image.

___High level___

```
\Graphics[mode][parameters]{name}
```
Just puts graphical image with given parameters. Mode is a optional parameter of figure environment (``h!`` __by default__ ). 

For tikz images parameters are parameters of ``tikzpicture`` environment.  
For JPG/PNG images parameters are parameters of ``\includegraphics`` command.

```
\Wraphics[number of narrow lines]{placement}[overhang]{width}[parameters]{name}
```
Does same thing as ``\Graphics`` but with wrapped text.

```
\Graphics[mode](Grid Description)[parameters]{name}[...]{...}
``` 

Creates a grid of images in manner of ``\Graphics command``.  
Taken from [here](https://tex.stackexchange.com/questions/72902/how-can-i-define-a-new-command-with-variable-number-of-parameters).

__Note:__ all commands above will __register usage__ - to avoid registering use starred version of command, e.g. ``\Graphics*``

___Low level___  
There is nothing. Just use 
```
\ResourceLoad{\PathToImage}{\GraphicsResource}{name}
``` 
that will declare ``\PathToImage`` command which just a path to loaded image.
 
__ToDo__:
- Specify grid syntax

#### Bibliography
``bibliography.lua``:
- ``initialize()`` - does nothing  
- ``finalize()``   - puts bibliography for sources and for references
- ``load(name)``   - returns path to ``.bib`` file


___High level___  

```
\source{sourcename}
```
```
\cite{citename}
```

Add sources and references respectively. As with graphics, use starred versions for silent usage.

___Low level___  
There is nothing. Just use 
```
\ResourceLoad{\PathToBib}{\BibResource}{name}
``` 
that will declare ``\PathToBib`` command which just a path to ``.bib`` file.

## Knowledge database
- Synonyms table
- Introduction table

```
Synonyms table: SYNONYM-NAME - SYNONYM-SCOPE - KNOWLEDGE-ID
Introduction table: KNOWLEDGE-ID - NOTE-ID
```

```knowledges.lua```

## Notes database
Notes database is Graph Database, so it does not have table structure.

``notes.lua``
- ``addTag(name)``
- ``addProject(name)``
- ``addCategory(name)``

# Databases Implementation
Resources and Knowledge databases are use KEY-VALUE model, DBMS: BerkleyDB. Notes database is 