Hyperloop is an integrated, distributed Ruby stack for rapidly building Web Applications. Historically web apps have been designed and developed in two components - the server-side or back-end, and the client-side or front-end.

Hyperloop breaks down the client-server barrier and lets you think about your application as a single *integrated* whole.  Hyperloop allows for the major functions of your application to be *distributed* across all the clients running the application. 

Hyperloop is not the first stack to take this approach, but what makes it unique is that you write in Ruby (instead of Javascript) and that it can interoperate easily with existing Rails applications.  

Traditional client-server applications use a Model-View-Controller structure.  Models sit on the server, Views sit on the client, and Controllers provide the interface between the Models and Controllers.

Hyperloop replaces the three MVC elements with five elements: Stores, Components, Actions, Models, and Policies (or SCAMP for short.)

Stores, Components, and Actions are the same elements of the React Flux architecture. Stores maintain the reactive *state* of the application, Components display the state, and Actions orchestrate activities of the application.  

Models conceptually are Stores plus Actions that are automatically distributed across all clients and are persisted on the central server.  Hyperloop uses ActiveRecord as the base for Models so that in most cases integrating with existing Rails applications is straightforward.

Finally, Policies define the regulations that govern who has permission to do what across the distributed application.

![](https://github.com/ruby-hyperloop/ruby-hyperloop.io/blob/master/images/SCAMP-schematic.png)
