[This page contains speculative potential direction for Hyperloop]

Hyperloop is an **Isomorphic Web Application Architecture.** which elevates the core principal of DRY to eliminate the replication of code in a highly responsive modern web application where computation is distributed between the clients (browsers or apps) and the servers. 

An Isomorphic Application consists of: 

+ **Components** for interfacing with the user and encapsulating user interactions
+ **Models** for accessing data and encapsulating business objects
+ **Operations** for mutating data and encapsulating business logic

Summary:

1 we will definitely use the Mutation/Operation concept but it needs a name like "Operation" that is a superset of mutation

2 "Operations" (aka mutations) are useful extension to a simple "method" because they
+ give some structure and convention on naming
+ make it clear that unlike a normal "method" there really is no instance data, and that this is just a stateless method
+ provides useful helpfulness like param typing and defaults, and validations
+ provides a common return value (as a promise) that is transparent to where the method actually executes. This allows Operations to be easily made server_only without effecting the client code

3 Extend the Policy mechanism to regulate which channels can call which server_only Operations. Like other regulations make it so the regulation can be placed either in a Channel policy (refering to the operations) or vice versa where the regulation is in the Operation, and refers to the channels that have access.

4 for simplicity the server_only key is all that is needed to move the codes execution to the server and use RPCs from the client. If the developer wishes to "hide" the code from the client the block can be wrapped with an unless RUBY_ENGINE == 'opal' guard

5 The only difference between mutations and operations is that mutations will persist some changes to the database.

6 No need to implement Trailblazer 2.0 railway style DSL at this time

7 Also I learned this: Its important to talk about "Isomorphic Applications" as opposed to isomorphic code. A lot of code in an isomorphic app will NOT run "everywhere".



