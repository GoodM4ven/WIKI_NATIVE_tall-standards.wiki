Laravel

### Package Development

- Internal package models will not have an observer-in-trait over-watching their changes. Instead, ensure that the observer is being applied directly on the model in the package service provider's boot method.
 
- ...
- ...