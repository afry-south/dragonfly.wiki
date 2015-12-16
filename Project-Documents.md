# Project Documentation
Most project documents are stored as LaTex formatted text. You can find information about LaTex [here](https://en.wikipedia.org/wiki/LaTeX).

## Requirement documents
Identified __use cases__ for the dragonfly project are described [here](https://github.com/afconsult-south/dragonfly/blob/master/doc/DragonflyUseCaseDescription.tex).

Based on the use case scenarios at set of __product requirements__ are created and defined. All product requirements for the dragonfly project are described [here](https://github.com/afconsult-south/dragonfly/blob/master/doc/DragonflyProductRequirementSpecification.tex).

When the product requirement have been identified and created, then __software requirements__ are created to meet the product requirements demands. Software requirements are done at system and sub-system level. The system is the whole Dragonly system with all its components and the sub-system is tied to the use case e.g. safety scenario creates the safety sub-system. All software requirements are described [here](https://github.com/afconsult-south/dragonfly/blob/master/doc/DragonflySystemRequirementSpecification.tex).

The software requirements are then added by priority to a __backlog file__ that contains all the requirements. The priority is then set by the project board and/or project members. The latest version backlog file can found [here](https://github.com/afconsult-south/dragonfly/blob/master/doc/DragonflyBackLog.xlsx). All requirements listed i the backlog must be handled and executed by an agile team. An SRS item may be in the following states:
* __To be analyzed__. This is the initial state, all added requirements must be set to this state.
* __Analyzing__. The team analyzes the requirements from sprint point of view, outcome of this activity is: 
    * User story document with a reference number. The story to sprint. Template of user story can be found [here](https://github.com/afconsult-south/dragonfly/blob/master/doc/dragonfly-user%20story%20Xnnn-template%20.tex).
    * Test specification document, listing all the tests and test cases needed for this story.
    * Implementation design document. Describing the software design and interactions to enable this functionality.
* __Analyzed__. When the above is done, then the team set this item to analyzed.
* __Ready to sprint__ is set by the project members/board when it is ready to be sprinted.
* __Sprinting__. Marks an ongoing activity.
* __Done__. The definition of done is set by the team, but it must at least have the following points met:
    * Well formatted and code.
    * Warning and error free code.
    * Tested code.
    * Test results of the specification.
    * Coverage of code.
    * SDD (Software Design Description) of implementations.

The team might add some more to the definition of "done".  