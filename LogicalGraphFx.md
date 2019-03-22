LogicalGraphFx is a prototype project to visulize complex connection between different objects.

The starting class for the demo is **Editor**. Before the editor can be used, you must start the unit test class SchemaTest. This class produce a sample scheme and store the values in the xml file called SchemeList.xml (config folder).

***
Important terminology:
##### Scheme: 
A schema is a representation of a complex relationship between objects

##### ALogicElement:
The ALogicElement is a part of schema. The member variables stores coordinates, dimension or other ui stuff. Every class is serializable and will be use for the XML-Import/Export.

##### AUIElement:
The AUIElement is the representing class for the screen/view. In this class is the ui for an intance of ALogicElement implemented.



