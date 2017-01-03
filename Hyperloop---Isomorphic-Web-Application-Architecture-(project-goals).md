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

# Operations

```ruby
# Define a command that signs up a user.
class UserSignup < Hyperloop::Mutation::Base

   ...allow_access to the currently logged in user channel.... <- some macro to do this
   # HyperLoop::Mutations use syntax consistent with React::Component::Base
   # here email and name are required, newsletter_subscribe is optional
    param :email, type: String, matches: EMAIL_REGEX
    param :name, type: String
    param newsletter_subscribe: false, type: Boolean

   # Instead of the render method we have the execute method
   # execute is called only if the inputs validate and the acting_user is authorized  
   # It does your business action. 
   execute(:server_only) do
    user = User.create!(params)
    NewsletterSubscriptions.create(email: params.email, user_id: user.id) if params.newsletter_subscribe
    # have to figure out how the below works... I am figuring that you have server side mutations as well
    UserMailer.async(:deliver_welcome, user.id)
    user
  end
end
```

## Authorization 

Authorization is baked into an Operation so the Operation will not execute if the authorization check fails. 

> [MITCH, would it make sense for the authorization check to be preformed automatically on both the client and the server? There is huge advantage of this step being client side as we can easily configure the UI elements in our components based on knowing what the acting_user can or cannot do,and it is very nice that that logic is spelled out to us in the Operation but it feels like there needs to be a catch-all where the check is re-preformed as it would be if we were calling in through an API] 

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
```



