project->project settings->plugins->create new plugin

enter tree is what happens when you enable the plugin

exit tree is what happens when you disable the plugin

everything happens through user interface scenes

@tool means that the script can run in the editor and not just the game

containers in godot are the different locaitons in the editor

CONTAINER_TOOLBAR is the list of things at the top.

use add/remove _control_to_container to add and remove things to the Godot engine editor

The toolbar is to the left of zero rather than the right

So, what do I want to add to the kanban?

A difficulty/time it takes enum to each task

A cumulative time it will take which will look at the cumulative time of each of the tasks that need to be completed prior to this one

The ability to create and delete difficulties to the enum

a coolness factor to each task

The ability to create a dependency relationship between tasks

A button on each task that allows for me to create a dependent task or create a task that depends on the current task

Each task will have a coolness/time span that's calculated based on the coolness and the timespan which means those both need number associated with them

The ability to sort by coolness, sort by timespan, and sort by coolness per timespan.

sort by coolness and sort by timespan should pop up a new window where it does that. Sorting by coolness/timespan is default in the main view

in the timespan and coolness windows, you can click and drag tasks. When you do that, you change the coolness and/or timespan, 