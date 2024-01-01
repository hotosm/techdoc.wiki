If you have not installed the required extensions already, do that first! [LibreOffice Extensions](LibreExtensions)

Here are overviews of how to create HOT architecture documentation using LibreOffice. You can also review a [walk-through](https://github.com/hotosm/techdoc/wiki/Architecture-Documents-Walkthrough#the-diagrams) of all diagrams.

# Solution User View 
The first and most critical view for describing an architecture is one that clarifies who is using the solution and what they are using it for. Knowing who and what is usually enough for an architect to design a solution without having detailed requirements and if detailed requirements exist it is a great way for the architect to summarize the details at a level useful to design the architecture.

[PDF](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Solution%20User%20Diagram%20How%20To.pdf) [ODT](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Solution%20User%20Diagram%20How%20To.odt)

# Conceptual Diagram 
A presentation-pretty version of the architecture is needed to present proposed architectures to a broad audience. This needs a conceptual depiction of the solution architecture that is accurate enough to ensure everyone is on the same page but pretty enough for a presentation. It is also useful to establish agreement on the architecture at a conceptual level before digging into more details.
 
[PDF](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Conceptual%20Diagram%20How%20To.pdf) [ODT](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Conceptual%20Diagram%20How%20To.odt)

# Information Flow 
A data flow view is a "go-to" for most architects. This is a simplified approach for capturing information flow between architecturally significant components. This, which shows the movement of information, and the next diagram (Component) which shows the static connectivity of components, together capture the logical level of a solution architecture.

[PDF](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Information%20Flow%20How%20To.pdf) [ODT](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Information%20Flow%20How%20To.odt)

# Component Model
This is the most technical of the diagrams we create at the solution architecture level. It shows the key components of the solution and how they are connected. It does not show data movement but shows static connectivity. Any component that offers an interface for other components has a connector labeled with the connection protocol. Basically, the components that utilize that interface connect to it!

[PDF](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Component%20Diagram%20How%20To.pdf) [ODT](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Component%20Diagram%20How%20To.odt)

# Activity Diagram
While this is not one of the "core four" we use for all solution-level architecture, UML Activity Diagram notation is a very effective way to show either component logic, processing flows, or how users engage with technology components. It shows the flow of *activities* (vs. the flow of information that the information flow diagram shows). You can also learn more [here](https://wittij.com/uml-activity-diagram).

[PDF](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Activity%20Diagram%20How%20To.pdf) [ODT](https://github.com/hotosm/techdoc/blob/main/instructions/LibreOffice%20Activity%20Diagram%20How%20To.odt)

