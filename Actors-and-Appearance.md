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
- **Setup**: where the appearance comes from, **Randomize**, scale and voice.
- **NPC Model**: the character editor for clan, face, hair and body.
- **NPC Equipment**: the gear, weapons, dyes and facewear.

## Placement

The **Placement** section on the **General** tab decides where the actor appears whenever the
scenario starts a run.

- **Position**: the spot the actor stands on. The crosshair button sets it to where your character
  is standing right now.
- **Rotation**: the direction the actor faces. The button next to it copies your characters
  facing.
- **Draw Offset**: shifts only the model, not the actor. See [The draw offset](#the-draw-offset).
- **Snap to surface**: on by default. See [Standing on things](#standing-on-things).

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
- **Pick from all NPCs**: searches every named NPC and battle NPC in the game, so you dont have to
  travel to them. See [The NPC list](#the-npc-list).
- **Import from file**: loads a `.chara` file. See [Character files](#character-files).
- **Import from clipboard**: the same, but from copied `.chara` text.

When you copy a character from the world, ARRP takes everything it can see: race, face, hair, body,
all gear with its dyes, weapons, glasses, voice, scale, and the exact colors, even ones outside the
character creators palette.

### Step 2: Adjust what is left

Below the buttons you see the race, tribe and gender the appearance came with, and two things you
can change right there:

- **Actor scale**: makes the actor bigger or smaller, on top of the height from its appearance. The
  game uses the same thing for the giant and tiny versions of its own NPCs. The slider goes from
  0.10 to 5.00. **Ctrl+click** it to type an exact value anywhere from 0.01 to 50.00.
- **Voice**: the voice used for emotes that come with a voice line, like `/cheer`. You can choose
  any voice the character creator offers for that race, tribe and gender, or **None**. Only human
  models have this; monsters always use their own sounds.

Everything else lives on the next two tabs. See [The character editor](#the-character-editor).

### The NPC list

**Pick from all NPCs** opens one list of the people and creatures in the game. Event NPCs are the
ones you talk to, battle NPCs the ones you fight. Pick a category and a source, then search by name.
One click takes the NPC and closes the list. The same person often shows up several times, once per
outfit.

This is the way to get monsters and other non-human models into a scenario. An entry brings its
model, its size, and its gear, weapons and facewear if it has any. It brings no voice.

The battle NPCs come from community data that pairs the names in the game with its models, so some
entries can be wrong or missing. If one looks off, try a neighbor with the same name.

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

### Randomizing an actor

**Randomize** on the **Setup** tab creates a stranger. With your current location as the **NPC
source**, they fit the area you are in. ARRP looks at the people who live in your current zone: the
clan and the outfit come from them, while hair, face and body come from anyone of that clan in the
game. Randomizing in Limsa gives you plenty of Sea Wolves, Tuliyollal gives you Helions, and all
without two actors looking alike.

With **All known NPCs**, the look comes from people all over the game.

Tick what you like under **Lock** and randomize again to change only the rest. Hair, face and body
only fit the clan they were made for, so locking one of them locks the clan too. A randomized actor
gets a voice, but no weapons.

Zones with too few people, like your own house, borrow from all over the game instead.

## The character editor

The **NPC Model** and **NPC Equipment** tabs change the actor directly. Nothing reaches the actor in
the scenario until you save, same as every other setting in the editor.

### The preview

Click the eye icon at the top of an actor, next to the trash can, and a preview actor stands 2 yalms
in front of you. It stays where it appeared, so you can walk around it, and it follows your changes
a moment after you stop dragging a slider. It stays on every tab of the actor, and goes away when
you click the eye again, select an action or the scenario, or close the editor.

The preview exists only for you and only while you edit, which also means you can work on an actor
from anywhere, even outside its scenarios zone.

### NPC Model

This tab offers what the character creator offers, and it asks the game for the options of each
clan. That is why you see **Ear Size** on an Elezen and **Tail Length** on a Miqote.

Picking another **Clan** or **Gender** resets the face, hair, body and colors to the defaults of the
new clan, because those values dont carry over. **Body type** is there for elders and children, but
the game doesnt have them for every clan, so the ones it lacks are greyed out. A character file with
such a body type spawns as **Normal**. Elders and children also have far fewer faces and hairstyles,
so **Face**, **Hairstyle** and the tail or ear shape only list what exists for them, as plain numbers.

**Faces and hairstyles** open a list when you click them. If NPCs of the clan use more than the
character creator offers, those sit on a **Special** tab, as numbered buttons because the game has
no icons for them.

**Colors** open a palette when you click them. Next to it sits a free color picker for anything the
palette doesnt have. Lip colors also get an opacity there, and skin colors a muscle tone, which
works alongside the **Muscle Tone** slider. If a swatch shows an exact color, its tooltip tells you.
Picking a palette color replaces it, and only for that one color.
Lip and face paint colors come in **Strong** and **Light** tabs. Both hold the same colors, the light
ones just cover less.

NPCs often use faces and hairstyles the character creator doesnt have. They keep working here, the
editor just shows their number instead of a picture.

Monsters and other non-human models have no character options, so the tab stays empty for them.

### NPC Equipment

Click a slot to search for an item, or pick **Nothing** to empty it. The two swatches next to it are
the dyes. You can set them on every item, even ones you cant dye in the game, since NPCs wear dyes on
those too. If a model has no place for a dye, it just doesnt show.

Gear only NPCs wear has no name or icon. It shows up as `(?)` with its model number and variant, and
the list above the search can narrow things down to **Items** or **NPC gear**. Search for the number
if you know it, or turn on the preview and click through. Not all gear fits every model, and an
unsupported combination results in visual glitches.

Picking a weapon that comes in pairs fills the off hand as well.

**Hide Weapons** and **Hide Headgear** are ticked for new actors and for imported files. Picking a
weapon or a hat unticks them, so you see what you just picked. **Close visor** works on headgear
that has one, and Viera actors also get **Hide ears**.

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

**The preview actor doesnt show up.**
Click the eye icon at the top of the actor, and keep the actor itself selected rather than one of
its actions. It needs a moment to appear after you stop changing things. Actors whose appearance
comes from another plugin dont have a preview.

**The actor in the scenario still looks the same after my edits.**
Save the scenario. The preview shows your edits right away, the scenario actor only after saving.

**Import failed.**
The file or the clipboard does not contain a `.chara` character. Files need at least a race, tribe
and gender.

**My imported character is the wrong size.**
Check the **Actor scale** after the import. It already includes the height multiplier from the file.
