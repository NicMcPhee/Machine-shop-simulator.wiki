# Prioritized list of refactorings

Below are our prioritized list of refactorings. Our initial plan is to tackle these in this order, but we may need to revise that plan as we move into the refactorings.

_You probably want to remove all my italicized "instructional" text as you work through the proposal._

_Make sure to commit frequently as you work. At a *minimum* you should commit after completing each refactoring so you can document that accomplishment in your commit message. For more complex refactorings you'll probably want/need to commit multiple times as you go._

## Refactoring 0

_Feel free to replace "Refactoring 0" with a more useful name like "Eliminate the array of machines"._

### Issue/bad smell being addressed

_Include a reference here to the issue this refactoring is addressing, including a link to the issue itself so we can look that up easily. For example:_

> This will address [Issue #22](https://github.com/NicMcPhee/Machine-shop-simulator/issues/22). The method `moveToNextMachine()` suffers from Feature Envy because it spends much of its time getting and modifying data from an instance of the `Job` class. This suggests that much of that logic more properly belongs in the `Job` class instead of in the `MachineShopSimulator` class.

### Planned refactoring

_What refactoring (preferably something with a name from one of the texts) do you plan to apply to the problem? For example:_

> Our plan is to initially extract one or more methods from `moveToNextMachine()` that isolate the parts of the logic that are particularly tightly tied to the `Job` class. We'll then move those methods into the `Job` class, making sure to provide any necessary data access back to `MachineShopSimulator` as we go.

### Technical difficulty

_How technically difficult do you expect this refactoring to be? For example:_

> The Eclipse refactoring menu will help automate both the method extraction and the method movement steps, so we expect the biggest challenge to be identifying method extractions that nicely set the state for the method movement step. It seems likely that there will be a certainly amount of trial-and-error in this part, especially since we're not very familiar with this code.

### Impact on the code

_How large an impact do you expect this refactoring to have on improving the code base? For example:_

> This helps address both this Feature Envy smell, but also the Data Class smell (where the `Job` class holds data but has no logic), and hopefully opens the door to moving other logic into `Job`. We suspect that this refactoring on its own will probably have a moderate (not small, but not huge) impact, but we hope that the sequence of refactorings that this kicks off will improve the clarity of many individual methods and the greatly improve the overall organization of the project by moving logic to more sensible locations.

***

## Refactoring 1

Etc., etc., etc.

***

## Refactoring 2

Etc., etc., etc.

***

# Outcomes

_For each refactoring you did, summarize the outcome. How difficult did the refactoring turn out to be? What was its overall impact? Are there new doors that this refactoring opened?_