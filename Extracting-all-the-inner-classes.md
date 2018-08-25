The original `MachineShopSimulator` class has four inner classes (`Task`, `Job`, `Machine`, and `EventList`) that really shouldn't be inner classes, e.g. the class `Task` below:

```Java
public class MachineShopSimulator {
        
    // top-level nested classes
    private static class Task {
        // data members
        private int machine;
        private int time;


        // constructor
        private Task(int theMachine, int theTime) {
            machine = theMachine;
            time = theTime;
        }
    }
...
```
In [this pull request](https://github.com/NicMcPhee/Machine-shop-simulator/pull/36) I extracted these four classes into their own files. 

In doing so I found I needed to modify/correct the encapsulation/visibility of both fields and methods. There were essentially three different issues that arose:

1. `private` fields that weren't really all that private
2. package-visible fields that I didn't really want to be package visible
3. methods that were `private` when they presumably should be `public`

The biggest issue was the first one. Several of the inner classes (like `Task` above) had their fields `private` as is common (and often recommended) practice in Java. Unfortunately this is a total sham; because `Task` is an _inner class_, it's fields are visible to `MachineShopSimulator` _and all the other inner classes_. This means that while it _looks_ like these are private fields, they are effectively public to all parts of the simulator. The other two issues were annoying, but not so odd.

Happily the IntelliJ field encapsulation refactoring tools made it pretty trivial to fix the the first two of these issues. The biggest issue is knowing how much exposure to provide. You could, for example, create getters and setters for *every* field, but then you might end up bloating things with getters and setters you don't need. It would be particularly unfortunate if you added setters you don't need, since that creates unnecessary exposure to other classes fiddling with what should be private fields. I dealt with by attempting the refactoring to move the inner class to its own file _before_ worrying about encapsulation, letting IntelliJ tell me what visibility problems would result. I then cancelled that refactoring, did the necessary encapsulations, and re-did the refactoring.

(Another approach which I didn't think about until later would have been to have created all the getter and setters at the beginning, do the desired extractions, and then use various issue-finding tools to identify getters and setters that are never actually called. Then those could be removed, and we wouldn't have any undesirable exposure.)

Using `Task` as an example again, we started with:

```Java
    private static class Task {
        // data members
        private int machine;
        private int time;

        // constructor
        private Task(int theMachine, int theTime) {
            machine = theMachine;
            time = theTime;
        }
    }
```

Trying to simply move this into its own file generated this warning from IntelliJ:

```
field Task.machine will become inaccessible from method MachineShopSimulator.moveToNextMachine(Job)  
field Task.time will become inaccessible from method Job.removeNextTask()
```

Looking at the two usages, it was clear that both were just reads:

* `int p = ((Task) theJob.taskQ.getFrontElement()).machine;`
* `int theTime = ((Task) taskQ.remove()).time;`

So I used the IntelliJ field encapsulation refactoring to created getters for both, making sure to click the "Use accessors even when field is accessible" box. If I hadn't checked that box, the references in classes like `Job` wouldn't have been changed to use the getter since (at the moment) `Job` has access to `time`. That changed `Task` to:

```Java
package applications;

// top-level nested classes
class Task {
    // data members
    private int machine;
    private int time;

    // constructor
    Task(int theMachine, int theTime) {
        machine = theMachine;
        time = theTime;
    }

    public int getMachine() {
        return machine;
    }

    public int getTime() {
        return time;
    }
}
```

and updated references to these fields to use the getters, such as:

```Java
int theTime = ((Task) taskQ.remove()).getTime();
```

I made similar changes to extract the other three inner classes into their own files.