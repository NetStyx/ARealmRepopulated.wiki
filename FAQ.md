# FAQ

Common questions and troubleshooting. Most pages also have a troubleshooting section of their own
at the end.

## General

### Can other players see my actors?

No. Your actors only exist on your own client. Nothing about them is ever sent to the server, so
other players, even when standing right next to them, see an empty spot.

The same goes the other way round: if a friend shares a scenario with you, you see it only after
adding it to your own plugin. See [Scenario Files](Scenario-Files#sharing-a-scenario).

### Why cant I target my actors?

On purpose, and it stays that way. Targeting a character is something the game talks to the server
about. A target the server has never heard of could cause trouble, so ARRP keeps its actors out of
reach of the targeting system altogether.

### Do my actors work everywhere?

A scenario runs in the area it was created in, on every world. In housing it is tied to the exact
ward and plot. See [Scenario Editor](Scenario-Editor#the-location).

### Does ARRP use a lot of performance?

A few actors here and there are no problem. Many scenarios with many actors in the same place can
slow the game down, just like a crowded city does. The [actor limit](Settings#the-actor-limit)
keeps that in check.

## When things do not show up

### My scenario does not start

Go through these in order:

1. **Is it turned on?** Its checkbox in the scenario list has to be ticked.
2. **Are you in the right place?** The location turns green in the list when you are. In housing, the
   ward and plot have to match too.
3. **Was it saved?** Changes in the editor only count after saving.
4. **Does it have actors?** A scenario without actors never starts.
5. **Do its conditions hold?** A grey funnel icon in the list means it is waiting for them. See
   [Scenario Conditions](Scenario-Conditions).
6. **Is there room?** If you are at the [actor limit](Settings#the-actor-limit), the scenario waits
   until some actors are gone. The bottom of the plugin window shows the numbers.
7. **Is Auto load scenarios off?** Then nothing starts by itself. Use `/arrp reload`, or see
   [Settings](Settings#auto-load-scenarios).

### My actors disappear during cutscenes

That is intended. Cutscenes need the slots the game uses for characters, so ARRP clears all its
actors when one starts. Once it ends, they come back and start their scenarios from the beginning.

With **Auto load scenarios** off, they do not come back by themselves. Use `/arrp reload`.

### My actors are gone after a zone change

Actors belong to their area, so they are cleared when you leave. When you come back, the scenario
starts from the beginning.

### My scenario played once and then stopped

**Loop scenario** is off, or its conditions stopped holding at the end of the run. See
[Finishing and looping](Actions#finishing-and-looping).

### Actors stop spawning once there are a lot of them

You have hit the [actor limit](Settings#the-actor-limit). ARRP brings a scenario out only as a whole,
so a scenario that does not fit entirely waits. You can raise the **Actor Soft Limit** up to 150.
Beyond that, the game itself runs out of room for characters.

## When things look or act wrong

### My actor floats or sinks into the floor

Leave **Snap to surface** ticked, and check that the **Draw Offset** is at zero. See
[Actors and Appearance](Actors-and-Appearance#standing-on-things).

### My actors are out of step with each other

Each actor runs its list at its own pace. Use [Sync](Actions#sync) actions where they need to meet,
or `/arrp reload` to start everyone over.

### My scenario never loops

One of the actors is stuck in an action without an end. See
[Actions › Troubleshooting](Actions#troubleshooting).

## Reporting a problem

If something does not work as described here, open an issue on the
[ARRP issue tracker](https://github.com/NetStyx/ARealmRepopulated/issues). It helps to include:

- what you did, and what happened instead
- the plugin version, shown on the **Info** tab
- the scenario, exported with **Export to clipboard** in the editor
- any red or yellow lines about ARRP in the Dalamud log (`/xllog`)
