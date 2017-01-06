Hyperloop is a framework writing rich responsive client applications. (period) 
What makes HyperLoop unique?
+ You write in Ruby (no JS)
+ Direct access to the shared synchronized application database described by Active Record Models
+ Direct access to server side *Operations*
+ Integrates easily with existing Rails application


## Open - to be discussed
+ **Decorators** for providing reusable methods that can be used by the components (do we need decorators at this time or could the be a future add - are they necessary to get out the door) 
+ Rails caching - where with no controllers? *Mitch: Somewhere around the routing mechanism I think*
+ This leads to the next point.  Lets say an operation is currently authorized for the acting_user.  Okay fine.  But lets say inside that operation we attempt to access some data that is *NOT* authorized for that user.  Do we accept that as okay or abort and rollback.
+ Terminology: "The policy regulation `allow_remote_operation` authorizes and Operation to be invoked from the client" - I think this is unclear as remote just means not-here. I am assuming that in this case you are saying that the operation can be preformed on the server? My view is that the reasons someone would want to specify something must be done on the server are security and practicality, so we need to make it easy for them to designate some code as only running on the server - like `execute_server_only` or something to that affect. *Agree that perhaps "remote" is not clear, and elsewhere we use client/server, so perhaps should stick with server.  Background thoughts on this:   A plain "vanilla" operation is isomorphic and will run on the same computer that it was invoked from.  If its invoked from the client (either in a component, or another operation) than it will run on the client.  If its invoked from the server (by a controller, or some other operation) than it will run on the server.  But what if the client wants to invoke a operation on the server?  The only thing we have to insure is that the client has permission to do that, so unless we want to have some redundancy (perhaps not a bad thing) the policy enabling the client to call the operation is all we need.* 
+ Promises on Server: So code is truly isomorphic we should have the promise library on the server.  However an operation on the server will always immediately return (i.e. its promise will be resolved.)  Is this dumb?
+ Code Structure: The book example for example will not run because we are not going to be able to find the operation without more qualification.  We need to come up with a standard code structure.  TrailBlazer pushes to keep related things together.  We can do some serious meta programming if we want to find classes that are in different parts of the class tree as long as they follow naming conventions.  Not sure if we want to do that or not. 
+ Rename Operation to Action:  Just a thought... but Action is shorter, and it makes sense that it where you put the "Action" parts of React.  Also it might make it clear that while like TB Operations, they are not quite the same.



## Agreed - outstanding
+ Validations in the models and also in the Operations? *Mitch: Trailblazer recommends in operations, we should support that?*
+ currently `acting_user` is defined for the sake of regulation only, and is only available on the server side, inside of regulation.  But you are the second person to intuitively believe it should be there... So there is some work to be done to make that happen 👍 
+ The Hyperloop framework should recommend a testing strategy (can we test the Operations outside the browser?) *Mitch: excellent point, not only a strategy but HyperLoop should provide clear test tools - I'll write some notes on this now*
+ When sending models back to the server should we send the unsaved state or the last saved state?  Both are possible, but certainly just referencing the model in its last saved state is easier.  However imagine you were running on the server and you added a `book` to a cart, and then without saving the cart invoked an operation on the cart.  You would certainly expect the operation to accept the in-memory cart, and then do stuff to it.  So I think in fact we need to send the current unsaved state to the server.  If the server saves it, the changes will get reflected by synchromesh. / Decision is to act as if it were all running on one machine - if an object is passed to an Operation then that's what gets executed (the object in its current state).

## Closed - resolved
+ we will definitely use the Mutation/Operation concept but it needs a name like "Operation" that is a superset of mutation - we are going with Operation
+ How coupled to Rails should this be? Elixir, Erlang and Phoenix calling? *Mitch: IMO we can tie to rails.  Why not tie to rails, makes our life simple, and what is the downside?* We tie it to Rails for now.
+ "Operations" (aka mutations) are useful extension to a simple "method" because they
    + give some structure and convention on naming
    + make it clear that unlike a normal "method" there really is no instance data, and that this is just a    stateless method
    + provides useful helpfulness like param typing and defaults, and validations
    + provides a common return value (as a promise) that is transparent to where the method actually executes. This allows Operations to be easily made server_only without effecting the client code
+ Extend the Policy mechanism to regulate which channels can call which server_only Operations. Like other regulations make it so the regulation can be placed either in a Channel policy (refering to the operations) or vice versa where the regulation is in the Operation, and refers to the channels that have access.
+ for simplicity the server_only key is all that is needed to move the codes execution to the server and use RPCs from the client. If the developer wishes to "hide" the code from the client the block can be wrapped with an unless RUBY_ENGINE == 'opal' guard
= The only difference between mutations and operations is that mutations will persist some changes to the database. (We don't need to discuss Mutations)
+ No need to implement Trailblazer 2.0 railway style DSL at this time
+ Also I learned this: Its important to talk about "Isomorphic Applications" as opposed to isomorphic code. A lot of code in an isomorphic app will NOT run "everywhere".




