# Plugin Integrations

A Realm Repopulated defines its actors in its scenario files and handles their whole lifecycle in its
own code. However, if you also use modding plugins, for mods, complete looks or body proportions,
and want them to handle certain aspects, you can let them work on these actors. None of these
plugins are required, and ARRP does not talk to them. It only makes its actors recognizable to
them.

> ⚠️ **Please read before asking for help** ⚠️
>
> A Realm Repopulated is distributed through the **official Dalamud plugin repository**. Plugins
> listed there follow the Dalamud plugin guidelines, and those guidelines rule out official support
> for third party plugins, meaning anything installed from a custom repository. Code from a custom
> repository has not been reviewed against the standards of the official repository, so you run it
> at your own risk. The popular modding plugins are widely used and trusted by the community, but
> they are third party plugins all the same. As the author of ARRP, I support the principle behind
> these guidelines and intend to uphold them.
>
> What that means for you:
>
> - **I gladly help with everything on the ARRP side.** The Integration tab, the stable actor name
>   and the **Leave appearance to other plugins** option are part of ARRP. If one of them does not
>   work as described here, or something on this page is unclear, please open an issue on the
>   [ARRP issue tracker](https://github.com/NetStyx/ARealmRepopulated/issues).
> - **My support ends where ARRP hands the actor over.** ARRP makes its actors recognizable to other
>   plugins, nothing more. Installing those plugins, setting up mods, designs or profiles, and any
>   undefined behavior caused by the interaction between the plugins are outside of what I can help
>   with. Their own documentation and communities know them best and are the right place to ask.
> - **Please keep these questions out of the official Dalamud channels.** That includes the goatcorp
>   GitHub repositories and the XIVLauncher & Dalamud Discord. Their support covers plugins from the
>   official repository only, and questions about third party plugins, including how they work with
>   ARRP, are not allowed there.

## How it works

The common modding plugins recognize a character by two things: its **name** and its **home world**.

By default, an ARRP actor has no fixed name and is only told apart by a number that changes with every
spawn. That keeps actors from getting in each others way, but leaves the modding plugins nothing to
hold on to. To change that, you give an actor a **stable actor name** (`Arrp Mira`, for example). The
actor then shows up like an ordinary player character with that name and your home world. In the
other plugin you set up that name and world just like you would for any other character.

## Requirements

The **Integration** tab in the actor inspector only shows up while one of the modding plugins from
[Step 2](#step-2-set-up-the-other-plugins) is loaded. If you load one of them while the editor is
open, the tab appears without a restart.

## Step 1: Give the actor a stable name

1. Open the scenario in the scenario editor and select the actor.
2. Switch to the **Integration** tab.
3. Fill in **Stable actor name**:
   - Leave the checkbox in front of the field **ticked**. ARRP then puts `Arrp ` in front of whatever
     you type, so the full name is always valid.
   - Type the second part of the name, e.g. `Mira`. It can be 2 to 15 latin letters, with hyphens and
     apostrophes allowed between letters. Anything else is removed as you type, and the name is
     capitalized the way the game expects (`mIRA` becomes `Mira`).
   - You can also click the **trowel** button to get a random valid name, if you dont need a
     readable one.
4. Click the **copy** button next to the field. It copies the full name (`Arrp Mira`) so you can
   paste it into the other plugin.
5. Save the scenario. The name takes effect the next time the actor spawns. If an actor is already
   standing around, `/arrp reload` respawns it.

Once a name is set, its shown next to the actors title in the inspector.

### The home world

An actor always takes the **home world of the character youre logged in with**. Thats the world
you pick in the other plugins, even while youre visiting another world.

If you play several characters on different home worlds, the same actor has a different home world
on each of them. Set it up once per home world in the modding plugins, or pick **Any World** in
their world selection so a single entry matches all of them.

### Without the prefix

If you untick the actor name checkbox, you can type any name without restrictions. The other
plugins expect a name that follows the games naming rules, though: two parts, each starting with a
capital letter, letters plus the odd hyphen or apostrophe. Without the prefix they may not recognize
the actor at all. Only use this if you know the plugin youre targeting accepts the name. If you are
playing in a different region, the naming rules of that region apply.

## Step 2: Set up the other plugins

Your actors can never be targeted, so the "use current target" buttons in other plugins wont pick
them up. **Always type or paste the name** and choose the world by hand.

### Penumbra: mods

Give the actor its own mod collection:

1. Open Penumbra and go to the **Collections** tab.
2. Under **Individual Assignments**, add a **Player** with the actors full stable name (e.g.
   `Arrp Mira`) and your home world.
3. Assign the collection that holds the mods for this actor.

### Glamourer: designs

Glamourer needs Penumbra, so the **Integration** tab shows up for it too. Use **Automation**, not
the **Actors** tab:

1. Open Glamourer and go to the **Automation** tab.
2. Create a new design set for a **Player** with the actors full stable name and your home world.
3. Add the design(s) you want and enable the set.

Changes you make to an actor in Glamourers **Actors** tab are only kept in memory. They survive a
respawn or a zone change (unless Glamourer is set to revert manual changes on zone change), but
theyre gone after a game restart or a Glamourer reload. Automation is saved and applies every time
the actor spawns.

A Glamourer design decides how the actor looks, so also tick
[Leave appearance to other plugins](#step-3-let-the-other-plugin-handle-the-appearance).

#### Syncing up after a change

After you change the actors automation, or tick or untick **Leave appearance to other plugins**
(Step 3), the actor may not look right straight away. Glamourer still remembers how the actor looked
before the change and compares the next spawn against that, so the first spawn after a change can
still come out wrong.

This only needs sorting out once. Either run `/arrp reload` a few times until the actor looks right,
or select the actor in Glamourers **Actors** tab and reapply its automation by hand. After that, it
stays in sync on every spawn.

### Customize+: body scaling

1. Open Customize+ and create a profile (or pick an existing one).
2. Assign it to the character with the actors full stable name and your home world.
3. Enable the profile.

## Step 3: Let the other plugin handle the appearance

> **Rule of thumb:** if another plugin should decide how the actor looks, tick
> **Leave appearance to other plugins** in the **Integration** tab.

The option shows up once the actor has a stable name.

### What the option changes

Every time an actor spawns, two things happen one after the other:

1. **ARRP dresses the actor** in the appearance from the editor.
2. **The other plugins change it**: they apply their complete looks, mods and body scaling.

So what you see is always ARRPs appearance with the other plugins changes on top. The option
decides what that bottom layer is:

- **Unticked (default):** the bottom layer is whatever you set up in the editor. The other plugin
  builds on top of that, so the same design can turn out differently on two actors that look
  different in ARRP.
- **Ticked:** ARRP leaves its own appearance out and every spawn starts from the same plain default
  appearance. The other plugin always gets the same starting point, so the actor looks exactly the
  way the plugin says, every time and everywhere. The **NPC Model** and **NPC Equipment** tabs are
  hidden, and the **Setup** tab shows a note that the appearance is handled elsewhere.

### When to tick it

- **Another plugin applies a complete look.** Such a plugin can remember what a character looked
  like when it first saw it. If the character later spawns as a different clan or gender, the plugin
  assumes the game changed it on purpose, and drops the body and face changes of the look (the gear
  stays). With the option ticked, the actor always spawns the same way, so this never happens.
- **The same stable name is used by more than one actor** (see
  [One name, one look](#one-name-one-look)).

### When to leave it unticked

When you want to keep the look you built in ARRP and only add to it, for example with mods that
swap textures, or with body scaling. Then ARRPs appearance is the one you want to see, and the
other plugin only refines it.

## One name, one look

The other plugins know nothing about ARRP scenarios. For them, `Arrp Mira` from your home world is one
character, whatever scenario or zone she appears in. Theyll apply the same design, mods and
scaling to every actor with that name.

Whether those actors end up looking the same depends on what ARRP puts underneath. With the option
unticked, each of them brings its own ARRP appearance, and the same design lands on a different base
each time. With the option ticked on all of them, they all start from the same plain default, and
the other plugins look is all thats left.

- **Reuse a name on purpose** if you want the same character in several scenarios, for example a
  shopkeeper who shows up in two different zones. Set her up once in the other plugin, and tick
  **Leave appearance to other plugins** on every actor with that name.
- **Use different names** for characters that should look different, even if theyre in different
  scenarios.

## Sharing scenarios

A scenario file only stores the actors name and the **Leave appearance to other plugins** setting.
Your mods, designs and profiles stay in the other plugins settings on your computer.

If you share a scenario, the person you share it with has to set up their own entries, for their own
home world. Let them know which mods or designs you used.

## Troubleshooting

**The Integration tab doesnt show up.**
None of the modding plugins from [Step 2](#step-2-set-up-the-other-plugins) is loaded. Enable one of
them.

**The other plugin doesnt apply to the actor.**
- Check the name, including the `Arrp ` part, and compare it with the copy buttons result.
- Check the world: it must be the home world of the character youre logged in with, not the world
  youre visiting, unless the entry is set to **Any World**.
- Make sure the name uses the prefix, or follows the games naming rules.
- Respawn the actor with `/arrp reload`.

**The actor doesnt look right after changing its look or the appearance option.**
The other plugin still compares it against the look from before the change. See
[Syncing up after a change](#syncing-up-after-a-change).

**The look is gone after restarting the game.**
It was set as a manual change, which is not saved. Set it up as described in
[Step 2](#step-2-set-up-the-other-plugins) instead.

**Only the gear of a look shows up; the body and face changes dont.**
The actor spawned with a different clan or gender than the other plugin remembers. Tick
**Leave appearance to other plugins** for that actor, so it always spawns from the same default.

**Actors with the same name look different in different scenarios.**
The other plugin applies the same changes to all of them, but each one starts from its own ARRP
appearance. Tick **Leave appearance to other plugins** on every actor with that name, so they all
start from the same default and only the other plugins look remains. If theyre meant to be
different characters, give them different names instead.
