
## Open - to be discussed

+ **Decorators** for providing reusable methods that can be used by the components (do we need decorators at this time or could the be a future add - are they necussary to get out the door) 
+ Rails caching - where with no controllers? *Mitch: Somewhere around the routing mechanism I think*
+ Validations in the models and also in the Operations? *Mitch: Trailblazer recommends in operations, we should support that?*

## Agreed - outstanding
+ The Hyperloop framework should recommend a testing strategy (can we test the Operations outside the browser?) *Mitch: excellent point, not only a strategy but HyperLoop should provide clear test tools - I'll write some notes on this now*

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




