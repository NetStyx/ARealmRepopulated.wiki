# Actions

Every actor works through its own list of actions from top to bottom. This page describes each
action and how several actors are kept in step.

## How actions run

Each actor has its own list of actions, shown under it in the outline. When a scenario starts a
run, every actor appears at its start position and begins with its first action. When an action is
done, the next one starts. Once all actors are through their list of actions, the run is over and,
if the scenario loops, starts again from the top. See [Finishing and looping](#finishing-and-looping).

The actors run side by side and do not wait for each other, unless you tell them to with a
[Sync](#sync) action.

### Adding and arranging actions

1. Select an actor, or one of its actions, in the outline.
2. Click the **+** button in the toolbar and pick an action. It lands right below the selected
   action, or at the end of the list.
3. Fill in its fields in the inspector on the right.

**Move up**, **Move down** and **Duplicate** in the toolbar work on the selected action. Delete it
with the trash button in the inspector (hold **Shift**) or through the right-click menu.

### Turning an action off

Every action has an **Enabled** checkbox next to its name in the inspector. A disabled action stays
in the list, but is skipped when the scenario runs. Handy for trying out a change without
losing the original. Double-clicking an action in the outline does the same.

### Fields most actions share

- **Npc Talk**: a line the actor says in a chat bubble while the action runs. See
  [Chat bubbles](#chat-bubbles).
- **Duration**: how long the action lasts, in seconds. `0` means it has no set length. What that
  means differs per action, and it is explained with each of them below.

## The actions

### Timing

#### Wait

The actor stands where it is for the **Duration**.

> **Rule of thumb:** a **Wait** with a duration of `0` never ends. Use it for an actor that should
> just stand around, but only as its last action, and only in a scenario without loops.

An endless **Wait** holds up the scenario: the run never finishes, so it never loops. New actors
start with a single endless **Wait**, so remember to give it a duration once you add more.

#### Sync

Makes the actors wait for each other. See [Sync](#sync).

### Pose and animation

#### Idle

Puts the actor back into its normal standing state: it ends any emote and stands up if it was
sitting.

**Idle pose** picks one of the standing poses you know from `/cpose`. `0` is the default.

- With a **Duration**, the actor holds the pose that long.
- With the default pose and no duration, the action only resets the actor and ends right away.
- With another pose and no duration, the actor holds that pose for good.

#### Emote

Plays an emote. Click the wand button next to **Emote** to pick one. You can search by name, number
or text command, like `/wave`. Emotes the game loops by itself, like `/dance`, are marked
**Looping**.

How long it lasts depends on the emote:

- **Looping emotes** run for the **Duration**. Without one, they run forever.
- **One-off emotes**, like `/wave`, play once and the action ends with the animation. Tick **Loop
  emote for duration** to repeat them for the **Duration** instead, or forever without one.

A few options only show up for the emotes they apply to:

- **Pose variant**: the variant of a sitting or sleeping pose, like the poses you cycle through with
  `/cpose`.
- **Stay in emote pose after end**: for emotes that put the actor into a pose, like sitting or
  dozing. Ticked, the actor stays in it when the action ends. Unticked, it gets back up.
- **Allow interaction with environment**: lets the actor use the furniture next to it. See
  [Sitting on chairs and lying in beds](#sitting-on-chairs-and-lying-in-beds).

#### Sitting on chairs and lying in beds

Actors can take a seat or go to bed like player characters do:

1. Bring the actor within 2 yalms of the chair or bed, either with its start position or with a
   **Move** or **Path** action before.
2. Add an **Emote** action with **Sit** for a chair, or **Doze** or **Sleep** for a bed.
3. Tick **Allow interaction with environment**.

When the emote starts, the actor steps onto the nearest free side of the furniture, turns the right
way and sits or lies down. **Doze** next to a bed becomes **Sleep** in the bed. If there is no
matching furniture close enough, the emote plays right where the actor stands.

To get the actor back up, end the emote. Leave **Stay in emote pose after end** unticked, or follow
up with an **Idle** action. The actor then stands up in front of the chair.

#### Timeline

Plays an animation straight from the pool of animations in the game, the ones emotes and NPCs are
built from. That gives you a lot more than the emote list, like the working or idling animations of
NPCs in town.

- **Add Timeline** adds an animation. Several animations play at the same time, for example one for
  the body and one for the face.
- Click the list button to pick an animation, or type its **Timeline ID**.
- **Slot** shows where on the actor an animation plays: the whole body, the upper body, the face and
  so on. The game decides that for each animation, and only one animation per slot can play, so the
  list does not offer animations for a slot that is already used.
- **Copy NPC** is the easy way: it lists the NPCs within 10 yalms of you, and copies whatever the one
  you pick is playing right now. It replaces all animations.

With a **Duration**, the action ends after that time. Without one, it ends when every animation with
**Wait** ticked has finished, which for a looping animation is never. Untick **Wait** and the action
does not wait for that animation.

The action never stops its animations. Whatever is still playing when it ends carries on into the
following actions until another action replaces it. That is how you chain animations: put several
Timeline actions in a row, or keep a face animation going while the actor walks a path.

Not every animation works on every model. If nothing happens, the animation probably does not
exist for that race or creature.

### Movement

#### Move

The actor turns towards a spot and goes there in a straight line. The action ends on arrival.

- **Position**: where to go. The crosshair button sets it to where you stand, and with the
  [debug overlay](Settings#the-debug-overlay) you can drag it in the world.
- **Speed**: how to get there. See [Speeds](#speeds).

#### Path

The actor follows a row of points along a smooth curve. That looks a lot more natural than a chain
of **Move** actions, which would turn sharply at every corner.

1. Walk to where the path should go and click **Add Point**. Each new point is placed where you
   stand.
2. Keep going: every new point is added below the selected one.
3. Select a point to change its **Position** and **Speed**, or to move it up, down or out of the
   path.

The path starts wherever the actor is when the action begins, so there is no jump to the first
point. A points **Speed** applies from that point on to the next one, and the first points speed
also covers the way to it.

**Tension** decides how round the curve is. `0` wobbles, `1` cuts the corners hard, and something
between `0.25` and `0.5` looks natural.

#### Rotate

The actor turns on the spot until it faces the given **Rotation**. The **Set Current Rotation**
button copies the direction you are facing.

#### Speeds

**Move** and **Path** offer the same choices:

- **Walking**: 2.5 yalms per second.
- **Running**: 6.3 yalms per second, the speed of a player character.
- **Sprinting**: 9.45 yalms per second.
- **Custom**: any speed from 0.1 to 20 yalms per second. The actor picks the walk, run or sprint
  animation closest to it and speeds it up or slows it down, so the steps still match the ground it
  covers.

### Lifecycle

#### Despawn

The actor fades out and is gone. It still counts towards your
[actor limit](Settings#the-actor-limit), and its list keeps going while it is invisible.

#### Spawn

Brings an actor back after a **Despawn**. It reappears instantly, wherever its earlier actions left
it.

You do not need **Spawn** at the start: every actor is there as soon as the scenario starts a run.

## Chat bubbles

Every action with an **Npc Talk** field can give the actor a line to say. The bubble only shows up
while you are within 10 yalms, so nobody talks to an empty street. It stays up long enough to read
it, about half a second per word.

- On an action with a **Duration**, the line is said once, when you are close by.
- On an action without a set length, which includes every movement action, the line is repeated
  every 15 seconds while you stay close.

## Sync

Without a **Sync**, every actor runs through its list at its own pace. That is fine for a crowd, but
not for a conversation, where one actor should answer only after the other is done talking.

A **Sync** is a meeting point. An actor that reaches one waits there until every other actor has
reached its own matching **Sync**. Then they all go on together.

In the outline they are numbered per actor, **Sync [1]**, **Sync [2]** and so on, and the first
**Sync** of one actor matches the first **Sync** of every other actor. For a conversation between
Mira and Tom:

| Mira | Tom |
| --- | --- |
| **Emote**: wave, says "Morning, Tom!" | **Wait** 2 seconds |
| **Sync [1]** | **Sync [1]** |
| **Wait** 3 seconds | **Emote**: bow, says "Morning, Mira." |
| **Sync [2]** | **Sync [2]** |

An actor that has used up all its actions counts as waiting at every **Sync** that follows. One
actor stuck in a never-ending action, like an endless **Wait**, holds up everyone.

## Finishing and looping

ARRP adds a hidden **Sync** at the end of every list, so a run is over only once all actors are
done. Then:

- **Without looping**, the actors disappear and the scenario stays off until you enter the area
  again or use `/arrp reload`.
- **With looping**, ARRP waits the **Delay between loops**, puts every actor back on its start
  position and starts the lists from the top. A looping scenario whose
  [conditions](Scenario-Conditions) no longer hold ends instead, and comes back once they do. It can
  also end mid-run or not at all, see [Choosing when it ends](Scenario-Conditions#choosing-when-it-ends).

Both settings are on the scenario itself. See [Scenario Editor](Scenario-Editor#scenario-settings).

### Scenarios that restart too fast

A looping scenario whose actors have nothing that takes time, like a **Wait** with a duration or a
path to walk, finishes a run in a blink and starts the next one right away, over and over. ARRP
keeps an eye on how long the runs take, counting the **Delay between loops**. Once the last 10 runs
took less than half a second on average, the scenario waits an extra second between runs. A
notification tells you which scenario it is, and it gets a warning sign in the
[scenario list](Scenario-Editor#the-scenario-list). Hovering the sign shows the average.

Give an actor something that lasts, or set a **Delay between loops**. The measuring starts over
when you save the scenario, so the sign goes away once the runs are long enough again.

An actor that was despawned at the end of a run stays hidden in the next one, until a **Spawn**
action brings it back. To have it appear fresh each time, start its list with **Spawn**.

## Troubleshooting

**The scenario never loops.**
Some actor is stuck in an action that never ends: a **Wait** or **Idle** without a duration, a
looping **Emote** without one, or a **Timeline** without one that waits for a looping animation. Give it a **Duration**. An actor without any actions
does the same, the outline marks it with a yellow warning sign.

**Actors do not wait for each other.**
Add a **Sync** to every actor at the point where they should meet.

**The actor does not sit on the chair.**
Check that **Allow interaction with environment** is ticked and that the actor stands within 2
yalms of the chair when the emote starts.

**A Timeline action does nothing.**
That animation does not exist for this model. Try another one, or copy it from an NPC of the same
kind with **Copy NPC**.

**The actor says "Tell the scenario writer that there is a problem with my path".**
Its **Path** action has no points. Add at least one, or remove the action.

**The chat bubble does not show up.**
You need to be within 10 yalms of the actor. On actions with a duration, the line is said only once.
