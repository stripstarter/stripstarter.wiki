## State Machine

[State Machine](https://github.com/pluginaweek/state_machine) is a gem used to manage internal state of an object.  For example, a Campaign could be "inactive", "active", "completed", etc.

The State Machine gem gives us useful tools for transitioning between states, as well as the ability to give us events to trigger (i.e. hooks) when states are changed (e.g. fire off an email when a Campaign transitions to "completed").

Currently, the state machine for Campaigns lives in a module which is mixed-in to the class.  Read up on the Github page for the gem to see what options are available on the object (e.g. '@campaign.activate!')