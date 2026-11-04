# Scenario Conditions

Conditions decide when a scenario is allowed to run. A scenario without conditions always runs.
With them, you can have a night watch that only walks its rounds after dark, a fisher who only shows
up in the rain, or a street musician who is there some of the time.

## How it works

A scenario runs only in its own area. Conditions narrow that down further: every condition you add
has to hold before the actors come out. So a scenario with "after dark" and "in the rain" only runs
on rainy nights.

ARRP checks the conditions about once a second. As soon as all of them hold, the actors come out.

> **Rule of thumb:** a scenario that has started finishes its run, unless you tell it otherwise.
> Conditions only decide whether the next one starts.

When conditions stop holding in the middle of a run, the actors finish what they are doing. At the
end of the run, instead of looping, they disappear. Once the conditions hold again, the scenario
comes back on its own. Nobody vanishes in mid-sentence just because the clock struck six.

### Choosing when it ends

**When conditions fail**, in the [scenario settings](Scenario-Editor#scenario-settings) on the
**Playback** tab, decides what happens when the conditions stop holding while the scenario runs:

- **Finish the current run**, the default, works as described above. A run that can never finish,
  because an actor waits endlessly, is the one exception: it ends as soon as the conditions fail,
  without counting a **Chance**.
- **End immediately** fades the actors out the moment a condition stops holding, a **Chance**
  included. A scenario that was cut short comes back once the conditions hold again, even without
  looping.
- **Keep running** uses the conditions only to start the scenario. After that it keeps running, and
  looping, until the area is loaded again.

## Adding a condition

1. Open the scenario in the [Scenario Editor](Scenario-Editor) and click the scenario title at the
   top of the outline.
2. Switch to the **Conditions** tab.
3. Click **Add condition** and pick one.

Each kind can be added once per scenario. A kind the scenario already has is grayed out in the list,
and **Add condition** is grayed out once the scenario has every kind. Two of the same kind would not
add anything anyway: two time windows only hold where they overlap. To exclude a time or weather, tick
[Invert](#inverting-a-condition) on the one you have. Older scenarios with several of the same kind
keep the first one of each kind.

Remove a condition with the trash button on it.

A condition that has nothing to match on yet, like a **Weather** condition with no weather ticked,
shows a yellow warning and is ignored until you fill it in. It never blocks the scenario.

## The conditions

### Eorzea time

Runs only during the given window of Eorzean time, the in-game clock.

- **From**: the start of the window.
- **Until**: the time the window ends. That minute itself is no longer part of it.

Drag the hours or the minutes left or right to change them, or double-click one to type it.
The minutes carry over into the hour, so dragging past 18:59 gives 19:00.

A window that ends before it starts wraps around midnight. The default, **From** 18:00 **Until**
06:00, covers the night. Setting both to the same time covers the whole day, so the condition does
nothing.

### Weather

Runs only while one of the weathers you tick is in effect. The list only offers weathers the area
can actually have, so you will not find snow in Limsa Lominsa.

### Chance

Makes the scenario show up only part of the time. **Chance** is the likelihood, from 0 to 100
percent. A roll holds until **Roll every** has passed, then the chance is rolled again. It starts
at one second.

With rolls every second, a waiting scenario with a low chance still appears fairly soon: at
10 percent, usually within some seconds. Where the chance really shows is at the end of a run. With
50 percent, a looping scenario goes on for another round about half the time, and otherwise takes a
break until a later roll brings it back.

A longer interval makes the scenario come and go in longer stretches. With 50 percent every
600 seconds, the actors are there or away for ten minutes at a time. Together with
**End immediately** (see [Choosing when it ends](#choosing-when-it-ends)), they also leave as soon
as a roll fails.

Each scenario rolls on its own, so two scenarios with a chance do not come and go together.

## Inverting a condition

Tick **Invert** on a condition to turn it around: it then holds when it normally would not.

- An inverted **Eorzea time** runs outside the hours, so an inverted night window means daytime.
- An inverted **Weather** runs in any weather except the ticked ones.
- An inverted **Chance** of 30 percent is the same as a **Chance** of 70 percent.

## Seeing the status

**In the editor**, the header bar at the top lists the conditions with their status:

- a check mark when they currently hold
- an hourglass when they do not, so the actors are not out

The editor leaves **Chance** out of this, since it changes with every roll.

**In the scenario list**, a scenario in your current area with conditions shows a funnel icon. When
the conditions do not hold right now, the icon and the title turn grey. Hover over the icon for the
details. Here, a **Chance** is counted, so the icon of a scenario with a chance can flip back and
forth.

The [server info bar entry](Settings#the-server-info-bar-entry) counts every scenario that is waiting
for its conditions.

## Troubleshooting

**My scenario does not show up, though it is the right time.**
Check the other conditions too: all of them have to hold at once. Remember that the time in **Until**
is not part of the window.

**My Weather condition does nothing.**
No weather is ticked, so the condition is ignored. The yellow warning on it says the same.

**The actors stay after the time is up.**
They finish their current run first. With a long run, that can take a while. See
[Finishing and looping](Actions#finishing-and-looping), or have them leave right away, see
[Choosing when it ends](#choosing-when-it-ends).
