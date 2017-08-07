## Aware NPC

This project is to provide basic intelligence to NPCs (non-playing characters) of a world in Evennia.

### Introduction

Creating NPCs who are aware of their surroundings, and can react to events in realistic ways, would require a basic perception system.  NPCs could pay particular attention to some signals (or input) and have default behavior associated with them.  Customizing these behaviors could be done through the code, or by plugging in the in-game Python system contrib.

This awareness has been divided in several layers:

* The @SignalHandler@ that throw signals, allow NPCs to subscribe to some specific signals (see the example below).
* The @ActionHandler@ which allows to add actions with various priorities, determining what the NPC should do.

### Examples

#### Random citizens

When created, a NPC citizen might:

* Subscribe to the "threat" signal.
* Execute the action "move randomly" with a very low priority.

If a threat signal is thrown (someone starting to kill this or other NPCs in a limited area, gunshot, winged creatures with harmful intent), the NPC is notified and adds the "flee" action with a higher priority.  This action overrides the "random movement" action.  The NPC will take several steps (move several rooms) in order to get away from the threat.  The distance will vary depending on the threat level.  When the threat is over or enough time has passed, the action is removed and the "random movement" action takes charge again.

```python
# When the NPC (citizen) is created
citizen.signals.subscribe("threat", action="flee")
# A little later, a threat signal is raised in the room where citizen is
location.signals.throw("threat")
# This example could also affect surrounding rooms at a maximum distance
location.signals.throw("threat", distance=4)
# In this case, NPCs standing in nearby rooms will be aware
# of the threat and know where it came from, fleeing in the
# opposite direction if possible
```

#### Mommy's watching

NPCs could also use this system to watch for other NPCs.  This might be handy for guards having to protect citizens.  It might also apply to a mother watching for her children.  If baby (NPC) throws a signal to say he is crying, or in pain, the mother could react by going toward him (action 1) and try to comfort (action 2).

```python
# When mother is created
mother.signals.subscribe("crying", "fred", action=("go_to_fred", "comfort_fred"))
# mother would watch only the signals that combine "crying" and "fred"
# ... later the baby cries
fred.signals.throw("crying", "fred")
```

In this case, we use several tags, both while subscribing and throwing signals.

... Continue ...