# Start up rules
It is important to make sure that all your variables initialized otherwise your rules might misbehave

## Persist
So normally on a reboot we would like to obtain the value of the variable just before the reboot, however we would not do this for all variables, why?
First of all we do not want to store a unnecessary data, this is typical all the switches, contacts, we might want to store when they are pressed, but storing the state does not make any sense.

So for the items that are not persisted we would like to add some initialization conditions:

