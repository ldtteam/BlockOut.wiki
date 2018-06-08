# Creating new Controls
## Controls? Elements? What now? Who?
BlockOut calls its controls, elements. However for simplicity sakes we will call them controls since most other Frameworks use that term. 

To implement a control properly you require the following things:
* An actual control class that implements the `IUIElement`-Interface, for the practice of this page we will call this class: `Foo`
* A factory class that implements the `IUIElementFactory<Foo>`-Interface, again for our practice we will call this class: `FooFactory`.

BlockOut provides handy abstract classes that help you with the first point. We will be using those since they take a lot of work away from us.
## Using the abstract classes. The right class for the job.
BlockOut provides two abstract classes by default:
* `AbstractChildrenContainingUIElement`
* `AbstractSimpleUIElement`
Name is basically programm. If you are developing a control that contains other controls, then you use `AbstractChildrenContainingUIElement`, if not `AbstractSimpleUIElement` will in most cases suffice.

There is another third option available to you: `AbstractFilteringChildrenContainingUIElement`, this option if for the controls that are parcticularly picky what they want to have as children. A good example is our `Button`, it will not take any other control that accepts click events.

