# This page contains speculative potential direction for Hyperloop

## Background
We have been thinking about where to take Hyperloop and believe we need to put a stake down that declares a ‘better’ architecture for a web application that borrows from the best of what is available today yet differentiates itself by overcoming some of the negative affects of the status quo. 

Also, I have been thinking long and hard about the key benefit Hyperloop can offer, and I believe it comes down to developer productivity (or conversely not wasting developer time) – allowing developers to do more, faster. This is what Rails offered (and still does) BUT you have to accept the constraints of multi page applications and overload your servers. 

Alternatively, to take advantage of the huge distributed processing power of client machines (an iPhone is more powerful than Cray’s used to be) you need to think about your UI as being an application on its own right written in JavaScript so you end up with this multi-layered monster of UI, API, controllers, push notifications, models, microservices, etc etc. In multi languages and technologies, all need testing and all needing teams of people to change anything. Innovation is sacrificed by the enormous weight of administration. 

Does it have to be this way? No! 

The answer however is not as simple as redefining the View layer or just moving to one Isomorphic language. You need to think about the whole web application stack and propose an architecture and set of technologies which do not take you down this path. 

What would an ideal web application architecture look like – what would be the goals?

+ Highly responsive UI (React based UI)
+ Distributed processing (uses client as appropriate)
+ API optional (used if needed for extensibility)
+ Client data synchronization as a part of the infrastructure (not application logic)
+ One set of business objects - models (available to client or server code)
+ Business logic mutation layer (easy to change and easy to test, runs on client or server)
+ One authorization system (for access and data distribution)
+ Database agnostic (through models)
+ One language Ruby (which will compile where needed – JS, Webasm, C via Crystal)

I think the mutation layer is important. https://github.com/cypriss/mutations this is clearly the base idea taken into TRB (the syntax is very similar) but in my opinion, is the very best part of TRB. The idea of keeping all your business logic in just one place is such a strong one and I believe a fundamental part of defining a new web architecture. Using the models is a great way to render data, the models describe the business objects well, but in not specifying where and how data is modified leads to spaghetti code. Defining an architectural lawyer where all data mutations exist (aligned with authorization) I think is key. The argument then about the need for an API is secondary - an API is necessity if you for example are giving 3rd party development access. The API layer then of course access the models for read and the mutations for writing data. The mutation code could be client or server (depending on the application).  I guess what I am saying is that the HyperMesh approach should not argue to overload the models, but take the view that the point of the model layer is to wrap the database. 

Baking in authorization is also key. One system should govern who can do what and what data is pushed to which client. Again, I don’t see this as a role of the model layer but something that works with the models, that data distribution technology and the mutation (business logic) layer. 

## Proposal

An Isomorphic Web Application (IWA) Framework as far as is practical shields the developer from worry about *where* code runs, and lets the developer focus on *what* the code should do.  In addition like any framework is supports a standardized structure so that code can easily be partioned, maintained and reused.  Hyperloop divides code into the following types:

+ **Models** for accessing data and encapsulating business objects
+ **Operations** for mutating data and encapsulating business logic
+ **Components** for interfacing with the user and encapsulating user interactions
+ **Decorators** for providing reusable methods that can be used by the components
+ **Stores** to provide a common access point for components to update and read state
+ **Routers** for matching routes to components

You will notice that there are no "controllers", ... blah blah ... going to bed but operations + decorators take care of the function of controllers.

Considerations

+ Rails caching - where with no controllers? *Mitch: Somewhere around the routing mechanism I think *
+ Validations in the models and also in the Operations? *Mitch: Trailblazer recommends in operations, we should support that?*
+ The Hyperloop framework should recommend a testing strategy (can we test the Operations outside the browser?) *Mitch: excellent point, not only a strategy but HyperLoop should provide clear test tools - I'll write some notes on this now*
+ How coupled to Rails should this be? Elixir, Erlang and Phoenix calling? *Mitch: IMO we can tie to rails.  Why not tie to rails, makes our life simple, and what is the downside?*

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

# Operations

```ruby
# Define a command that signs up a user.
class UserSignup < Hyperloop::Operation 
   # note no base, as I doubt you would ever subclass off of something else
   # thus Operations can only be defined as subclasses of HyperLoop::Operation

   # restrict access to the operation to logged in users.
   allow_remote_access { acting_user }

   # HyperLoop::Mutations use syntax consistent with React::Component::Base
   # here email and name are required, newsletter_subscribe is optional
    param :email, type: String, matches: EMAIL_REGEX # matches would be a cool add to React::Components!
    param :name, type: String
    param newsletter_subscribe: false, type: Boolean

   # Instead of the render method we have the execute method
   # execute is called only if the inputs validate and the acting_user is non-nil (in this case)  
   # It does your business action. 
   def execute
    user = User.create!(params)
    NewsletterSubscriptions.create(email: params.email, user_id: user.id) if params.newsletter_subscribe
    # have to figure out how the below works... I am figuring that you have server side mutations as well
    UserMailer.async(:deliver_welcome, user.id)
    user
  end
end
```

## Authorization 

`Operation`s executing on the client side are subject whatever Authorization policies are defined.  For example if an `Operation` attempts to read or update a Model, the Model's access policies will be enforced.  This is sufficient as the only access that the client has is through the models, so protecting the models will protect the server.

On the other hand an Operation executing on the Server has access to the entire server environment.  For example consider an Operation that uses a payment processor API - client access to server side operations must therefore be regulated independently of the model policies.   

To regulate client access to server regulations, the policy mechanism defines the `allow_remote_access` regulation which can be defined either in the Operation itself, or in a Policy:

```ruby
# the regulation can be defined directly in the operation class:
class UserSignup < HyperLoop::Operation
  allow_operation { acting_user } # must have a logged in user to do this operation
  # allow_operation { acting_user.admin? } # would mean only admins could do the operation
end

# alternatively the regulations can be grouped in a general policy class (i.e. ApplicationPolicy or OperationPolicy)
class OperationPolicy
  allow_operation(UserSignup, SomeOtherOperation) { acting_user }
end

# or even better
class OperationPolicy
  UserSignup.allow_operation { acting_user }
end
```



