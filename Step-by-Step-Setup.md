After migrating the code to your project, let's pin this component to an actor!  

1. Create a new Blueprint Actor Class
2. Choose the Rotatable Component from the Actor Blueprints Component Browser  
3. On Begin Play enable input and setup a simple action mapping input in your project's input settings, e.g. Left Mouse Button
4. The Rotatable Component offers two methods to hook up an input to:  
   **StartCirculationTracking**  
   **EndCirculationTracking**  
Bind those to your Input Event's Pressed and Released parameters.
5. Within the Components Details Panel under Events you find an Event called **Update Actor Rotation**. Use this in your Actor Blueprints event graph to bind the components output to your Actor or a Mesh that this Actor contains.
6. Add a simple static mesh, e.g. a Cube to your Actor.
7. Hit Play, hold LMB and circulate your mouse!  

Anything explained above is already implemented in the project provided by this repository.
