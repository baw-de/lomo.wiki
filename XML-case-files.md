All data required to run a certain **LoMo** case is stored to text files using the [Extended Markup Language (XML)](https://en.wikipedia.org/wiki/XML). It is possible to edit such a file in a text editor, however a specific structure is necessary.

## Elements
The corresponding XML element name and data type for a parameter in the **LoMo** GUI can be found in the `Help > Parameters` menu. 

## Case version
As the **LoMo** source code evolves, the structure of the **LoMo** case files will too. The `version` attribute of the `BAWLomoCase` root element in the XML files is the current used case version. Please mind, that this version number does not correspond to the **LoMo** release version number. A case file with a wrong version number cannot be opened in a newer **LoMo** version. It is necessary to adjust the case version number and to add, delete or rename certain elements in the XML document structure. Changes which will brake backward compatibility will be mentioned in the [CHANGELOG.md](https://github.com/baw-de/lomo/blob/master/CHANGELOG.md) file.

## XML schema
The sturcture of a **LoMo** case XML document is also defined in the [XML schema definition (XSD)](https://en.wikipedia.org/wiki/XML_schema) file: [BAWLomoCase.xsd](https://github.com/baw-de/lomo/blob/master/src/main/resources/de/baw/lomo/core/data/BAWLomoCase.xsd). The file can be used in an XML editor which supports XSD to validate a **LoMo** case document.