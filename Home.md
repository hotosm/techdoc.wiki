# HOT Technical Documentation Wiki
This is the Wiki for the HOT Documentation project. Here you will find guidance on creating documentation for any of the HOT projects.

Don't want to learn, just eager to dive in? Here is how you [get started](Getting-Started) :rocket:.

<img src="https://github.com/hotosm/techdoc/blob/main/instructions/HOT_Tech_Doc_Overview.png)" width="90%"/><br/>

The landscape of documentation for HIT can be divided into two broad categories:
* [**Functional Design Documentation**](#functional-design-documentation): Describes what a solution does. 
* [**Technical Design Documentation**](#technical-design-documentation): Describes how the solution does it. Technical design documentation can be broken down into [Architecture Design Documentation](#architecture-design-documentation), [Design Documentation](#design-documentation), and [Code-Level Design-Documentation](code-level-documentation)

There is also a [recommended folder structure](Recommended%20Folder%20Structure) for technical documentation.

## Functional Design Documentation
:bookmark: More guidance coming soon...<br/>
| Area | Description | Example Types of Documentation |
|------|-------------|------------------------|
| Scoping | High-level overview of the functionality for a solution, component, or change | - [Features](https://scaledagileframework.com/features-and-capabilities/)<br> - [Solution User View](Architecture-Documents-Walkthrough#solution-user-diagram) |
| Functionality | Narrative descriptions of functionality to be delivered | - [Stories](https://scaledagileframework.com/story/)<br> - [Use Cases](https://www.figma.com/resource-library/what-is-a-use-case/)
| Interface Design | Visual assistance to ensure solution matches intent | - [Wireframes](https://designshack.net/articles/graphics/what-is-a-wireframe/)<br> - "Camera Ready" Art<br> - Annotated Screenshots |
| Acceptance | Details for ensuring intent of functionality is implemented | - [Requirements](https://community.atlassian.com/t5/Jira-Software-articles/The-art-of-writing-good-requirements/ba-p/1482103)<br> - [Acceptance Criteria](https://resources.scrumalliance.org/Article/need-know-acceptance-criteria) |


## Technical Design Documentation

### Architecture Design Documentation
You can select the links below to learn more about each documentation type, or follow our [architecture documentation walkthrough](Architecture-Documents-Walkthrough) for a step by step. This process is based on the Wittij People-Centric Architecture Method and references some articles on their web site.

| Area | Description | Example Visual Documentation | Example Narrative Documentation |
|------|-------------|------------------------------|---------------------------------|
| Ecosystem Architecture | High-level overview of all the solutions within the HOT architecture ecosystem | - Block Diagram<br> - [Information Flow - Overlay Narrative](Architecture-Documents-Walkthrough#information-flow) |
| Solution Scope | Conceptual level architecture of a specific solution (e.g. Tasking Manager) | - [Solution User View](Architecture-Documents-Walkthrough#solution-user-diagram)<br> - [Conceptual Architecture](Architecture-Documents-Walkthrough#conceptual-view)| |
| Solution Design | Logical level architecture of a specific solution (e.g. Tasking Manager) | - [Solution User View](Architecture-Documents-Walkthrough#solution-user-diagram)<br> - [Conceptual Architecture](Architecture-Documents-Walkthrough#conceptual-view)<br> - [Information Flow](Architecture-Documents-Walkthrough#information-flow)<br> - [Component Model](Architecture-Documents-Walkthrough#component-model) |- [Risks](Architecture-Documents-Walkthrough#risks)<br> - [Assumptions](Architecture-Documents-Walkthrough#assumptions)<br> - [Decisions](Architecture-Documents-Walkthrough#decisions)|

### Design Documentation
:bookmark: More guidance coming soon...<br/>
| Area | Description | Example Visual Documentation | Example Narrative Documentation |
|------|-------------|------------------------------|---------------------------------|
| Data Design | Design for the data stored by a solution | - [Conceptual Data Model](https://www.vertabelo.com/blog/conceptual-logical-physical-data-model/)<br> - [Logical Data Model](https://www.vertabelo.com/blog/conceptual-logical-physical-data-model/) | - [Data Dictionary](https://www.splunk.com/en_us/blog/learn/data-dictionary.html) |
| Integration Design | Designs for the integration between components of the solution | - [Sequence Diagrams](https://www.geeksforgeeks.org/unified-modeling-language-uml-sequence-diagrams/)<br> - [Information Flow](Architecture-Documents-Walkthrough#information-flow) | - Interface Specifications|
| Component Design | Designs for the components of the solution | - [Activity/Flow Diagrams](https://wittij.com/uml-activity-diagram/)<br> - [Class Diagrams](https://blog.visual-paradigm.com/beginners-guide-to-class-diagrams/)<br> - Data Design | - “Fit-for-purpose” Design |

### Code-Level Documentation
:bookmark: More guidance coming soon...<br/>
| Area | Description | Example Visual Documentation | Notes |
|------|-------------|------------------------------|---------------------------------|
| Datastore Docs | Details of the data structure storing the data | - Data Model (Physical) | *Ideally 2-Way sync between physical model and implementation* |
| API Documentation| Details for using API's provided by the solution | n/a | *Ideally Generated from Code Comments* |
| Module / Class Documentation | Details on the implementation of modules and classes | - Visual Navigation<br/>- Class Diagrams | *Ideally Generated from Code Comments* |
| Code Comments | Contextual guidance within the code for developers | n/a | **The cornerstone of execution design documentation! ** |
'
## Additional Learning!
Here are some additional (free) sources if you want to dig in and improve your technical documentation skills!
* UML 
  * https://www.guru99.com/uml-tutorial.html
  * https://www.freecodecamp.org/news/uml-diagrams-full-course/
  * https://www.uml-diagrams.org/index-examples.html
  * https://cs.nyu.edu/~jcf/classes/g22.2440-001_sp09/handouts/UMLBasics.pdf
  * https://archive.org/details/schaums_outline_of_uml-0077107411/page/n5/mode/2up
  * https://www.coursera.org/learn/software-engineering-modeling-software-systems-using-uml
* UML Class Diagrams. 
  * https://www.edx.org/learn/software-engineering/ku-leuven-uml-class-diagrams-for-software-engineering
* Data Modeling / Entity Relationship Diagram
  * https://online.stanford.edu/courses/soe-ydatabases0003-databases-modeling-and-theory
  * https://www.edx.org/learn/relational-databases/university-of-maryland-baltimore-county-relational-database-design
* Visual Paradigm UML Samples. 
  * https://circle.visual-paradigm.com/diagram-examples
* General
  * https://agilemodeling.com/



