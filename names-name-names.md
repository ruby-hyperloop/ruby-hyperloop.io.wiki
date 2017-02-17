| gem | repo | base class | mixin | notes |
|-----|------|------------|-------|-------|
| hyperloop | hyperloop | --- | --- | defines `Hyperloop` module just provides config for now... maybe more later? |
| hyper-react | hyper-react | `Hyperloop::Component` | `Hyperloop::ComponentMethods` |  I think the gem name vs Component name is great actually.  It will allow us to have a hyper-preact gem for example |
| hyper-store | hyper-store | `Hyperloop::Store` | `Hyperloop::StoreMethods` `Hyperloop::Boot` |  |
| hyper-operation | hyper-operation | `Hyperloop::Operation` `Hyperloop::ServerOp` | `Hyperloop::PolicyMethods` | not seeing a viable use case for mixing in operations, however operations brings in the policy mechanism which can be mixed in |
| hyper-mesh | hyper-mesh | --- | --- | Adds mechanisms to rails ActiveRecord |

