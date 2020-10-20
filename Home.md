# React-Typescript-best-practices

# React

## 1. Keep components small and function-specific

As we all know, with React, it’s possible to have huge components that execute a number of tasks. But a better way to design components is to keep them small, so that one component corresponds to one function. Ideally, a single component should render a specific bit of your page or modify a particular behavior. There are many advantages to this:

* Function-specific components can be standalone, which makes testing and maintenance easier.
* Each small component can be reused across multiple projects.
* Components executing general functions can be made available to the community.
* With smaller components, it’s easier to implement performance optimizations.
* It’s easier to update smaller components.
* Bigger components have to perform harder and may be difficult to maintain.
