# Settings

The **Options** tab of the plugin window, plus the **Info** tab and the server info bar entry. Open
the window with `/arrp`. Every change takes effect and is saved right away.

## Auto load scenarios

On by default. When you arrive in an area, ARRP loads every enabled scenario that belongs there,
and after a cutscene it brings them back.

While the option is on, ARRP also watches the scenario files: when a file changes, its scenario
restarts, whether you saved it in the editor, ticked its checkbox in the list or edited it by hand.
See [Scenario Files](Scenario-Files).

With the option off, nothing loads or restarts on its own, and saving or switching a scenario on or
off has no effect until you reload. Use the rescan button in the **Scenarios** tab or
`/arrp reload` to start the scenarios of the area you are in by hand. The rescan button turns yellow
while changes in your area are waiting for a reload.

## The server info bar entry

**Show DTR Entry** is on by default. It adds an entry to the server info bar at the top of the
screen, the bar that also shows the time and your world:

- A boxed **S** followed by a number: that many scenarios are running in your area right now.
- A boxed **S** followed by a prohibited sign: no scenario belongs to this area.

Hover over it for the details:

- **Loaded scenarios**: scenarios whose actors are out in the world.
- **Loaded actors**: how many actors that adds up to.
- **Waiting for conditions**: scenarios that belong here but have no actors out yet. Usually their
  [conditions](Scenario-Conditions) are not met, but a scenario held back by the
  [actor limit](#the-actor-limit) is counted here too.

Click the entry to open the plugin window. You can also hide it through the server info bar settings
of Dalamud, where it is listed as **ARealmRepopulated Scenario Entry**.

## The debug overlay

**Enable debug overlay** is on by default. While a scenario editor is open and you are in that
scenarios area, it draws the selected actor into the world:

- a red ring where the actor starts, and a green ring where it ends up
- lines along its moves and paths, with the selected action in green
- numbers on the points of a path
- markers you can drag to move the actor, a path point or a move target

Without the overlay you can still type in every position, but you lose the dragging. If you never
edit scenarios, you can turn it off. It never shows while no editor is open.

## The actor limit

**Actor Soft Limit** caps how many actors all your scenarios together may have out at once. The
slider goes from 10 to 150, and starts at 100.

ARRP brings a scenario out all at once or not at all. If its actors would push the count over the
limit, the whole scenario waits and tries again about once a second. As soon as there is room, for
example because another scenario finished, it comes out on its own.

### Why it cannot go higher

The game has a fixed number of slots for characters it draws on your client, and it uses them for
its own things too: cutscene actors, minions, and so on. Running out of them is likely to crash the
game. So on top of the soft limit there is a hard limit of 180 objects, counting everything on your
client, not only ARRP actors. It cannot be raised.

That is also why a scenario may wait even though you are below your soft limit: when the game
itself fills the slots, during a cutscene for example, the hard limit kicks in first.

### Keeping an eye on it

The bottom of the plugin window shows the current numbers on every tab:

- **Loaded Scenarios**: running scenarios, against the enabled scenarios for this area.
- **Spawned Actors**: your actors against the soft limit. The number turns yellow when you get
  within 50 of the limit, and red within 10.
- The **(?)** marker next to it shows all objects on your client against the hard limit.

## The Info tab

- **Help**: a quick start with a **Show the introduction again** button that reopens the
  [first-start introduction](Getting-Started#the-first-start-introduction), and an **Open wiki**
  button that brings you here.
- **Changelog**: what changed in each version, newest first. The version you have installed is shown
  in green.
