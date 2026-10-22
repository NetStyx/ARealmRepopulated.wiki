# Actors and Appearance

Actors are the characters a scenario brings into the world. This page covers where they stand and
what they look like. What they do once they are there is on the [Actions](Actions) page.

## Adding and removing actors

Open a scenario in the [Scenario Editor](Scenario-Editor) and click **Add Actor** in the toolbar
above the outline. The new actor starts out with:

- your characters current position and facing, so stand where you want it before you click
- a random name that fits its race, like a name the game might hand out
- a single **Wait** action, so it has something to do
- the default appearance: a Hyur Highlander woman in plain clothes

To make a copy, select the actor and click **Duplicate**. The copy keeps every action and the whole
appearance, and lands right below the original. Right-clicking an actor in the outline gives you
the same options plus **Move up**, **Move down** and **Delete**.

There is also a trash button at the top right of the actor inspector. It only works while you hold
**Shift**, because deleting an actor takes all of its actions with it and cannot be undone. The
**Delete** in the right-click menu asks no questions, so pick it with care.

There is no limit on actors per scenario, but there is one across all scenarios together. See
[Settings](Settings#the-actor-limit).

### The name

The **Name** field tells your actors apart in the editor. The button next to it rolls a new random
one.

**Display actor name** decides whether that name also shows above the actor in the game world, the
same way names show above other characters:

- **Never**: no name above the actor. This is the default, so your existing actors look the same as
  before.
- **Always**: the name shows, whatever your own nameplate settings say.
- **Game default**: the name follows your nameplate setting for NPC names in the Character
  Configuration. If NPC names only show when targeted, the name stays hidden, because you can never
  target an actor.

Like the game, a name gets smaller with distance and fades out at 50 yalms. An actor with an empty
name never shows one.

## The actor inspector

Select an actor in the outline and the inspector shows its tabs:

- **General**: the name, where the actor stands, and whether it looks at you.
- **Setup**: where the appearance comes from, plus scale and voice.
- **NPC Model**: the appearance values, for reference.
- **NPC Equipment**: the gear the actor wears, for reference.

## Placement

The **Placement** section on the **General** tab decides where the actor appears whenever the
scenario starts a run.

- **Position**: the spot the actor stands on. The crosshair button sets it to where your character
  is standing right now.
- **Rotation**: the direction the actor faces. The button next to it copies your characters
  facing.
- **Snap to surface**: on by default. See [Standing on things](#standing-on-things).
- **Draw Offset**: shifts only the model, not the actor. See [The draw offset](#the-draw-offset).

> **Rule of thumb:** walk to the spot, face the way the actor should face, and click both "set to
> current" buttons. Fine-tune with the marker in the world afterwards.

### Moving the actor in the world

You can drag the actor around with a marker right in the game world instead of typing numbers:

1. Make sure **Enable debug overlay** is ticked in the [Settings](Settings#the-debug-overlay). It is
   on by default.
2. Select the actor itself in the outline, not one of its actions.
3. Click the arrows button next to **Position**. It turns green.
4. Drag the arrows to move the actor, or the ring to turn it. Position and rotation change together.

The marker only shows up while you are in the scenarios zone and the spot is on your screen. A red
ring on the ground shows where the actor starts.

### Standing on things

When the scenario starts a run, ARRP puts the actor onto whatever is below it: ground, floors,
furniture. The game does the same for every character it creates. It looks from a little above the
stored height, so a position that ended up slightly inside a floor or a rug still works out.

Untick **Snap to surface** if the actor should stay at exactly the height you stored, for example
on a spot the game would not let a character stand on, like a narrow ledge or a rooftop beam.

### The draw offset

**Draw Offset** moves the model away from the spot the actor stands on, without moving the actor
itself. It is meant for models the game draws in the wrong place for your purpose, like a creature
that should hover above the ground.

Paths, distances and the furniture an actor sits on are still measured from its position, not from
where the model is drawn. The undo button puts the model back onto the ground.

The draw offset has its own arrows button for the world marker. Only one of the two can be moved at
a time, since both markers would otherwise sit in the same spot. The offset marker shows up where
the model ends up, with a green line back to the actors position.

## Looking at you

**Track player position** in the **Behavior** section is on by default. When you come within about
4 yalms, the actor turns its head to look at you, and looks away again once you leave. Only the head
moves, the body keeps facing where it was.

Not every model can turn its head. Many monsters and other non-human models simply ignore this.

## Appearance

### Step 1: Pick a source

The **Setup** tab has six buttons. Each one replaces the whole appearance of the actor.

- **Pick from nearby NPC**: lists the NPCs within 10 yalms of you, with a search box. Hovering a row
  draws a line to that NPC, so you can tell which is which.
- **Pick from yourself**: copies your own character.
- **Pick from target**: copies whoever you have targeted. Greyed out without a target.
- **Pick from preset**: a list of battle NPCs from the game. See
  [Battle NPC presets](#battle-npc-presets).
- **Import from file**: loads a `.chara` file. See [Character files](#character-files).
- **Import from clipboard**: the same, but from copied `.chara` text.

When you copy a character from the world, ARRP takes everything it can see: race, face, hair, body,
all gear with its dyes, weapons, glasses, voice, scale, and the exact colors, even ones outside the
character creators palette.

### Step 2: Adjust what is left

Below the buttons you see the race, tribe and gender the appearance came with, and a few things you
can change:

- **Actor scale**: makes the actor bigger or smaller, on top of the height from its appearance. The
  game uses the same thing for the giant and tiny versions of its own NPCs. The slider goes from
  0.10 to 5.00. **Ctrl+click** it to type an exact value anywhere from 0.01 to 50.00.
- **Voice**: the voice used for emotes that come with a voice line, like `/cheer`. You can choose
  any voice the character creator offers for that race, tribe and gender, or **None**. Only human
  models have this; monsters always use their own sounds.
- **Hide Weapons** and **Hide Headgear**: both are ticked for new actors and for imported files.

Gear, dyes, face and race cannot be edited here. To change them, set them up on a character or in
a character file, and take the appearance over again.

### Battle NPC presets

**Pick from preset** opens a list of the battle NPCs in the game, the enemies and creatures you
fight. Pick a category and search by name. One click takes the preset and closes the list.

This is the way to get monsters and other non-human models into a scenario. A preset brings its
model, its size, and its gear and weapons if it has any. It brings no voice.

The list comes from community data that pairs the names in the game with its models, so some
entries can be wrong or missing. If a preset looks off, try a neighbor with the same name.

### Character files

**Import from file** takes `.chara` character files. ARRP reads the race, tribe and gender, every
face, hair and body value, face paint, glasses, voice, all gear and weapons with their dyes, and the
exact colors.

If the file was saved with a height multiplier (a character made larger or smaller than normal),
ARRP turns that into the **Actor scale**, so the actor comes out the same size as the saved
character. Whether weapons and headgear were hidden is not stored in these files, which is why both
boxes are ticked after an import.

**Import from clipboard** does the same for `.chara` text you copied. The button flashes
"Import success!" or "Import failed!" for a moment, so you know whether it worked.

### NPC Model and NPC Equipment

These two tabs show what the actor currently looks like: the face, hair and body values on **NPC
Model**, and the item in every gear slot on **NPC Equipment**. They are there to check what an
appearance contains. To change something, pick a new source on the **Setup** tab.

**Advanced Colors** at the end of **NPC Model** says whether the appearance carries exact colors
from outside the character creators palette.

## What actors cannot do

- **They can never be targeted.** That keeps them out of the way and keeps the game from treating
  them like real characters. See [FAQ](FAQ#why-cant-i-target-my-actors).
- **They have no nameplate.**
- **They are always fully visible while spawned.** To make an actor appear and disappear, use the
  **Spawn** and **Despawn** actions. See [Actions](Actions).

## Troubleshooting

**The arrows button next to Position is greyed out.**
The debug overlay is off. Tick **Enable debug overlay** in the [Settings](Settings#the-debug-overlay).

**The world marker does not show up.**
Select the actor itself, not one of its actions, and make sure you are in the scenarios zone with
the spot on your screen.

**The actor stands slightly in the air or sinks into the floor.**
Leave **Snap to surface** ticked, so the actor is put onto the surface below it. If it is ticked and
the actor still floats, check the **Draw Offset**.

**The actor does not look at me.**
Check **Track player position**, and come within about 4 yalms. Some models cannot turn their head.

**Import failed.**
The file or the clipboard does not contain a `.chara` character. Files need at least a race, tribe
and gender.

**My imported character is the wrong size.**
Check the **Actor scale** after the import. It already includes the height multiplier from the file.
