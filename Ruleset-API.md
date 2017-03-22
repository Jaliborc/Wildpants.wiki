Work in progress

## Registering Rulesets
#### `Addon.Rules:New(id, name, icon, func)`


## Accessing Rulesets
#### `Addon.Rules:Get(id)`


````
{
  id = 'myrule',
  name = 'My Ruleset',
  icon = 'banana.tga',
  func = 
  children = {
     {
        id = 'myrule/subset',
        name = 'My Subset',
        icon = 'apple.tga',
        func = ,
        children = {}
     }
  }
}
````

#### `Addon.Rules:Iterate()`
Returns an iterator over all registered rules. In our example case, this would include both _My Ruleset_ and _My Subset_.

#### `Addon.Rules:IterateParents()`
Returns an iterator over all registered rules at the top level of the hierarchy. In our example case, this would include only _My Ruleset_. 
