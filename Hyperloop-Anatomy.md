#### Stores

+ This is where the state of your App lives.  
+ These are the same as Flux stores.  
+ Keep Stores simple!

#### Components

+ These are React components written in Ruby
+ They display the state of the store
+ They also bind user input events to *Actions*

![](https://github.com/ruby-hyperloop/ruby-hyperloop.io/blob/master/images/SCAMP-schematic.png)

#### Actions

+ Actions update stores
+ Connect to external APIs
+ Can be automatically dispatched or execute complex business logic
+ Can run on the client or server

#### Models

+ Are ActiveRecord models accessible synced between client and server
+ Combine Stores and Actions
+ Like Stores they should be kept simple and sweet

#### Policies

+ Protect Remote Actions and Models from unauthorized Access
+ Should be grouped in separate policy files