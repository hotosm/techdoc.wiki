# Architecture Documentation Walkthrough

This provides a step-by-step overview of the architecture documentation process. Each section covers the concept and provides links to additional information about creating each diagram/document. You can also learn more about the mechanics of [how we do this in LibreOffice](archdocs_libreoffice_howto.md).

The sections below show a progression of diagrams and information. It usually makes sense to start at the top and work your way down, but you will likely find that as you dig in and think through the architecture, it is helpful to start drafting all of them so you can put what you learn where it belongs.

Architecture is a collaboration activity where the architect leads the discussion, facilitating a team to reach a consensus. The architecture products referenced below are for guiding that collaboration.

## Benefits of Solution Architecture
Before we dig in, let's remind ourselves of the value of design:
* Provides an iterative approach for you (and collaborators) to think through the design.
* Ensures everyone is on the same page early and keeps everyone on the same page. Avoid late-in-the-game Whatabouts?
* Streamlines processes - marketing, “buy in,” and approval - by providing a clear, shared vision of the architecture.
* Drives understanding down the person-chain. People not in the initial design discussions and people arriving later to the party.
* Enables early identification of risks and issues, which drives better decisions.
* Saves money! Resolving issues on paper is less expensive.

## The Diagrams
### Solution User Diagram
The first diagram to create is the solution user diagram, which identifies all the roles using the application along with the key activities they will be performing. It is a way for an architect to understand enough of the application functionality to design the architecture. It also provides a simple, single view for anyone to understand application usage. If there are existing requirements, the architect can review those and use them to validate their understanding of the architecture. If there are not any, it is a quick and easy diagram to create to gather enough requirements for the application to be successful at designing the architecture.

On a solution user diagram, each user role is depicted using a labeled box. The word role here does not refer to an authentication role within an application, but a logical description of the role of an end user. Then, the key activities the user will perform using the system are listed in the box. Like this:<br/> 
|  Manager  |
|-----------|
| - Sends Emails<br/>- Reads Reports<br>- Watches Cat Videos|

You can actually create these "diagrams" in almost anything - including, as you can see above, markup! We create these in LibreOffice. Here is an example:<br>
<img src="images/Tasking%20Manager%20Solution%20User.png" width="75%"/><br/>
More guidance on creating a Solution User diagram can be found in this article [Solution User Diagram for Rapid Scoping](https://wittij.com/solution-user-diagram-for-rapid-scoping/).

### Conceptual View
Next, you should create a conceptual view. This is a "presentation-friendly" view of the architecture. It trades off precision and completeness for accuracy. It provides a very high-level view of the architecture. It is a simple "swim-laned" boxes and lines diagram with architecture tiers. The diagram contains 5 tiers:
* The first tier is the users from the solution user diagram above. Sometimes you can aggregate multiple roles into a single user because they all use the architecture the same, but they should at least map to those.
* The second tier represents the "channel" used to access the solution. Some examples of channels are phones, web browsers, and desktop applications. 
* The 3 remaining tiers contain the technical components of the solution. The middle tier is usually reserved for integration platforms used to connect other systems, leaving the column closes to the users for components the users directly interact with, and the last column for back-end components that are part of the solution, but not used directly by the end users. 
We create these in LibreOffice. Here is an example:<br>
<img src="images/Tasking%20Manager%20Conceptual.png" width="75%"/><br/>
More guidance on creating a Conceptual View can be found in this article [Master the Conceptual Solution Architecture Diagram](https://wittij.com/conceptual-solution-architecture-diagram/).

### Information Flow
Onto the information flow! Architecture diagrams are much easier to follow if you create separate static and dynamic views. A dynamic view, like the information flow, shows the movement of data through the diagram. This diagram is intentionally called an *information* flow and not a *data* flow, because is should be at a high enough level that the information flowing is described in high-level, easy to understand terms vs. any details about the data elements themselves.
The information flow diagram uses a [Unified Modeling Language (UML)](https://www.uml.org/what-is-uml.htm) construct called an information flow to show the flow of information between components in the solution.
It looks like this:<br/>
<img src="images/Information%20Flow%20Excerpt.png" width="50%"/><br/>

Each rectangular box is called a component. In the UML notation, a flow can be identified between any two items (components, classes, objects, nodes, etc.). We use it to identify any places in the architecture where information is stored, like the system of record for the information or a temporary storage location. A dotted line with an arrow indicates the direction of information flow between any two components. The label on the line provides a high-level description of the information that is flowing. The label should not describe the technical details of the information transfer, but the nature of the information, e.g. "coordinates." We create these using LibreOffice and the UML Elements extension. Here is an example:<br/>

We create these in LibreOffice. Here is an example:<br>
<img src="images/Tasking%20Manager%20Information%20Flow.png" width="75%"/><br/>

You can learn more about UML and information flow construct by googling or read the guidance on creating an Information Flow diagram in this article [Information Flow Diagram: Go with the Flow](https://wittij.com/information-flow-diagram).

### Component Model
The component model is the most technical diagram produced at the solution level. (There will be other, lower level-diagrams done as part of [more detailed design](/hotosm/techdoc/wiki#design-documentation). A component model is another standard diagram in the Unified Modeling Language (UML). It is for capturing a static view of the architecture and shows the key components in the architecture and how they are all wired together. It can be used for lower levels of the architecture, but we use it here to capture components at the solution level.

| Shape | Description |
|-------|-------------|
|<img src="images/Component.png"/>|**Component.** You use the component shape to represent architecturally significant components in the scope of the architecture represented by the diagram. The icon in the upper right identifies the box as a component. It is labeled with a logical name and classified using a logical type (aka. “stereotype”), like "service".​|
|<img src="images/Lollipop.png"/>|**Provided Interface.** This connects to a component to signify an interface provided by that component for other components to consume. The label indicates the capability provided by that interface. On this level of a diagram we label the connector with the protocol used to interact with that component, like REST or RPC. |
|<img src="images/RequiredInterface.png"/>|**Required Interface.** This is added to a component to show that the component requires another component to provide a specific interface for it to operate. On our architecture diagrams, those U-connectors will connect to the required interfaces above. Since a complex diagram sometimes gets messy with so many U's, we sometimes can also just connect a line from a component to a required interface on another connector.|
|<img src="images/Note.png"/> |**Note.** These are pretty self-explanatory! Use to capture questions when "in progress" or important details when done, but get worried if you have lots of notes on the diagram - it may mean you are using the wrong diagram. Most of what you need to communicate here should fit in the other diagram shapes.|
|<img src="images/Dependency.png"/>|A dotted arrow indicates that the component where the arrow originates is dependent on the component to which the arrow terminates.|

We create these using LibreOffice and the UML Elements extension. Here is an example:<br/>
 
<img src="images/Tasking%20Manager%20Component.png" width="75%"/><br/>
More guidance on creating a Component diagram can be found in this article [UML Component Diagram: Embrace the Boxes, Lines, and Lollipops](https://wittij.com/uml-component-diagram/).

## The Rest...
While narrative is not the best way to document an architecture, there is some additional narrative information worth capturing beyond the diagrams when designing and documenting an architecture.

### Assumptions
Sometimes, assumptions are needed to close gaps where solution details are not yet fully known in order to complete the design. This can include constraints that are in place ("Component must use Postgres for data storage"), dependencies ("Back End upgrade project must complete before this will work"), or even decision unknowns ("Assuming the latest version of Chrome will work with this, but will need a POC to confirm."). 

HOT tracks assumptions for each project and for the overall architecture in TBD.

### Decisions
An architecture decision log captures the key decisions made while designing an architecture. They include the reasoning that led to the decision as well. 

At the same time, lots of narrative isn't useful, so you should only capture an architecture decision when necessary. You can tell a decision is necessary if:
* It took analysis and debate to determine the right decision
* It won't otherwise be clear from the rest of the architecture that this decision was made
* It is a bad decision

What? A bad decision? Yes. Often, other factors force an architect to make a bad decision. You especially want to track bad decisions, because than you can fix them in the future. The most common reasons for making a bad decision, behind not putting appropriate thought into the decision, are not enough time, not enough money, or a gap in the capability of a component of the architecture.

HOT tracks decisions for each project and for the overall architecture in [this architecture decisions register](https://github.com/hotosm/techdoc/blob/main/decisions).

One markdown file is created for each decision.

Guidance for capturing a decision can be found in the [decision log template](https://github.com/hotosm/techdoc/blob/main/decisions/_Architecture_Decision_Template.md).


### Risks
As solution architecture choices are made, each one has the potential to present risks. For the purposes of solution architecture, a risk is a decision that could potentially have a bad outcome. **For example, if I select an open-source component with a very inactive community, there is risk that the component will at some point stop being supported.**

Risks can be project-related ("we may not get this completed in time") or production-related ("once this is up and running in our production environment something might go wrong").

We quantify risks by looking at the likelihood of the bad outcome happening and the impact if that outcome were to happen.

HOT tracks decisions for each project and for the overall architecture in [this risks folder](https://github.com/hotosm/techdoc/blob/main/risks).

One markdown file is created for each risk.

When we log a risk, we identify the following:
* **Risk.** A statement of the risk. *The Wizbang component is owned by a commercial company so may be un-open-sourced at some point.*
* **Impact.** What bad will happen if that risk happens. *A new component would need to be developed to read the unique format it uses to save data.*
* **Severity.** How bad would it be if this happened: negligible, marginal, critical, catastrophic. *Critical*
* **Likelihood** How possible is it that this happens: rare, unlikely, possible, likely, certain. *Possible*
* **Response** Explanation of how this risk will be handled. Common approaches are: Acceptance, Mitigation, Monitoring/Preparation. *Possible*

The template (and guidance) for capturing a decision can be found in the [risk template](https://github.com/hotosm/techdoc/blob/main/decisions/_Architecture_Risk_Template.md).

More guidance on risk, how to detect it, and how to record it can be found in this series of articles [Leveraging Risk for Solution Architecture](https://wittij.com/leveraging-risk-for-solution-architecture/).

(This process is based of the Wittij People-Centric Architecture Method and references some articles on their site.)

