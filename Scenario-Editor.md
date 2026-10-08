# Scenario Editor

The scenario editor is where scenarios are built. It holds the scenarios settings, its actors and
the actions each actor performs. This page covers the scenario list, the editor window and the
settings of a scenario.

## The scenario list

Open the plugin with `/arrp`. The **Scenarios** tab lists your scenarios, those of your current area
first. Each row has:

- **A checkbox** that turns the scenario on or off. Unticking it takes its actors away at once;
  ticking it brings them out, if you are in the right area.
- **The location**, with a map button that opens the in-game map of that area. The name turns green
  when you are there.
- **The title**. A **(?)** next to it shows the description. A funnel icon means the scenario has
  [conditions](Scenario-Conditions#seeing-the-status).
- **A wrench button** to open the scenario in the editor.
- **A trash button** to delete it. It asks first, and a deleted scenario is gone for good.

The checkbox in the **Location** header limits the list to the area you are in. It is ticked every
time you open the window, so untick it to see everything. The search box filters by title.

In the header on the right, **+** creates a new scenario and the folder button opens the folder the
scenario files are stored in. See [Scenario Files](Scenario-Files). The button on the left reads the
folder again.

## Creating a scenario

Go to the area the scenario should run in, then click **+**. The new scenario is tied to the place
you are standing in. Your exact position does not matter here, only the area. Your actors take
their positions separately.

Nothing is written to disk until you save. Closing the editor before that drops the new scenario.

## The editor window

The editor has two parts:

- **The outline** on the left: the scenario at the top, every actor below it, and under each actor
  its actions.
- **The inspector** on the right: everything about whatever you selected in the outline.

Above them, a header bar sums up the scenario: its title, its area, its conditions, how many actors
it has, and whether it loops. An eye icon next to the area tells you whether you are standing in
it. Actors only come out while you are.

You can have several editors open at the same time, for different scenarios.

### The outline

The toolbar above the outline:

- **Add Actor**: a new actor at your position. See
  [Actors and Appearance](Actors-and-Appearance).
- **+**: a new action for the selected actor. See [Actions](Actions).
- **Move up** and **Move down**: move the selected actor or action.
- **Duplicate**: copy the selected actor or action, right below the original.

Right-click an actor or action for the same options plus **Delete**. That **Delete** happens right
away, without asking.

Click the arrow in front of an actor, or double-click it, to fold its actions away. Double-clicking
an action turns it on or off.

An actor without any actions gets a yellow warning sign. It still appears, but it does nothing, and
the scenario cannot loop until you give it an action.

### Deleting from the inspector

The trash button at the top right of the inspector deletes the selected actor or action. It only
works while you hold **Shift**. There is no undo.

## Scenario settings

Click the scenario title at the top of the outline. The **General** tab holds:

- **Title**: the name in the list and in the editor.
- **Description**: a note for yourself, shown behind the **(?)** in the list.
- **Loop scenario**: on by default. The scenario starts over once all actors are done. Off, it plays
  once, and comes back the next time you enter the area or use `/arrp reload`.
- **Delay between loops**: seconds between the end of one run and the start of the next.

The **Conditions** tab decides when the scenario runs. See [Scenario Conditions](Scenario-Conditions).

How a run ends and starts over is described under
[Finishing and looping](Actions#finishing-and-looping).

### The location

The **Location** of a scenario is the area it belongs to, and it only runs there. The game only
knows positions within the area you are in, so an actor placed in Gridania would end up in some
random spot in Limsa Lominsa.

To move a scenario, stand in the new place and click **Set to Current Location**. The positions of
the actors stay the same, so you will usually want to place them again too.

**Housing** is handled more strictly, because every ward and every house shares the same map:

- In a residential district, the scenario only runs on the same world, in the same ward and
  subdivision.
- Inside a house or an apartment, it also has to be the same plot.

Anywhere else, the world does not matter. A scenario made in Limsa Lominsa runs in Limsa Lominsa on
every world and in every instance.

## Saving

The buttons at the bottom right:

- **Apply** saves and keeps the editor open.
- **Save & Close** saves and closes it.
- **Discard & Close** throws away everything since the last save.

Closing the window with its **X** discards as well, and there is no warning about unsaved changes.

While you edit, the actors in the world keep playing the last saved version. When you save, that one
scenario starts over from the beginning with your changes. Other scenarios keep running.

### Copying a scenario through the clipboard

The two buttons at the bottom left export the whole scenario to the clipboard as text, and import
it back. That is how you share a scenario, or duplicate one. See
[Scenario Files](Scenario-Files#sharing-a-scenario).

Importing replaces everything in the open editor. In a scenario that was already saved, saving
afterwards overwrites it.

## Troubleshooting

**My scenario does not start.**
Check that its checkbox in the list is ticked, that you are in its area (green location name), and
that its conditions hold. A scenario without actors never starts. See also
[FAQ](FAQ#my-scenario-does-not-start).

**My changes do not show up in the world.**
Changes only apply when you save. Use **Apply** to save without closing the editor.

**My scenario switched itself back on or off.**
The editor keeps the on/off state from the moment you opened it. If you tick or untick the scenario
in the list while its editor is open, saving in the editor sets it back. Change it in the list after
closing the editor.

**I cannot find my scenario in the list.**
The list only shows the area you are in. Untick the checkbox in the **Location** header.
