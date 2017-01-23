#### Stores...

+ are where the [state of your App lives.](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Store-Anatomy#stores-are-where-the-state-of-your-application-lives)  
+ are just like [Flux stores.](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Store-Anatomy#stores-are-like-flux-stores) [*(more about Flux...)*](http://blog.andrewray.me/flux-for-stupid-people/)  
+ should be kept [simple and synchronous!](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Store-Anatomy#keep-stores-simple)

#### Components...

+ are views written in a [Ruby DSL for React.](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Component-Anatomy/_edit#react-components-in-ruby) [*(more on React...)*](https://facebook.github.io/react/)
+ [display the state](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Component-Anatomy/_edit#displaying-stores) of the [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores)!
+ also [bind user input events](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Component-Anatomy/_edit#binding-input-events) to [**Operations**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#operations)!

![](https://github.com/ruby-hyperloop/ruby-hyperloop.io/blob/source/source/images/SCOMP-schematic.png)

#### Operations...

+ are like [Trailblazer **Operations**](). [*(more on TrailBlazer...)*](http://trailblazer.to/)
+ and also [work like Flux Actions](). [*(more on Flux...)*](http://blog.andrewray.me/flux-for-stupid-people/)
+ can update the [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores).
+ can [connect to external APIs]()!
+ like Flux Actions, can be [automatically dispatched]()!
+ can [execute complex business logic]()!
+ can [run on the client or server!]()

#### Models...

+ are [**ActiveRecord**](http://guides.rubyonrails.org/active_record_basics.html) models accessible on client and server. [(*more on ActiveRecord...*)](http://guides.rubyonrails.org/active_record_basics.html)
+ are built on [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores) and [**Operations**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#operations).
+ like [**Stores**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#stores), should be kept [simple and sweet!]()

#### Policies...

+ protect Remote [**Operations**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#actions) and [**Models**](https://github.com/ruby-hyperloop/ruby-hyperloop.io/wiki/Hyperloop-Anatomy#models) from [unauthorized access.]()
+ can be grouped in [Policy classes]() separate from the classes being protected.