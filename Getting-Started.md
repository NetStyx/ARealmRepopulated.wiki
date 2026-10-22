# Getting Started

How to install A Realm Repopulated and bring your first actor to life.

## Installing the plugin

ARRP is in the official Dalamud plugin repository, so there is nothing to add first.

1. Open the Dalamud plugin installer from the main menu, or type `/xlplugins` in the chat to open
   it directly.
2. Search for **A Realm Repopulated** under **All Plugins**.
3. Click **Install**.

The plugin has a single window. You open it with the settings button in its entry in the plugin
installer.

## The commands

- `/arrp` opens the plugin window, or closes it if it is already open.
- `/arrp reload` reads the scenario files again, throws away every scenario in the current area
  and starts them again from the beginning. Handy after a cutscene, or whenever actors got out of
  step. The rescan button in the **Scenarios** tab does the same.

The plugin window has three tabs:

- **Scenarios**: your scenarios, and where you create and edit them. See
  [Scenario Editor](Scenario-Editor).
- **Options**: see [Settings](Settings).
- **Info**: a short help page with buttons that open this wiki or the first-start introduction,
  and the changelog of every version.

## The first-start introduction

The first time you log in with the plugin installed, a **First Start** window greets you. It
explains in a few lines what ARRP is for, and has two buttons worth pressing:

- **Spawn Demo NPC** creates a small demo scenario right where you stand. An actor appears in front
  of you, says hello, explains a thing or two in chat bubbles, runs off, and comes back a few seconds
  later to do it again.
- **Toggle Settings** opens the plugin window, where the demo shows up as a scenario called
  **Introduction to scenarios**.

The demo is an ordinary scenario. Open it in the editor to see how it is put together, or delete it
once you have seen enough.

The introduction shows up on its own only once. To see it again, press **Show the introduction
again** on the help page of the **Info** tab.

## Your first scenario

A scenario belongs to the place where you create it, so first go where your actor should live.

### Step 1: Create the scenario

1. Open the plugin with `/arrp`.
2. On the **Scenarios** tab, click the green **+** button. The scenario editor opens, already tied
   to the area you are standing in.
3. Click the scenario title at the top of the outline and give it a **Title**, like `Busy market`.

### Step 2: Place an actor

1. Walk to the spot where the actor should stand, and face the direction it should face.
2. Click **Add Actor** in the toolbar above the outline. The actor takes your position and facing.
3. On the **Setup** tab, pick an appearance. **Pick from yourself** is the quickest way to try
   things out, **Pick from nearby NPC** copies someone standing close to you.

[Actors and Appearance](Actors-and-Appearance) has every option.

### Step 3: Give it something to do

A new actor comes with a single **Wait** action, so it just stands there. Select the actor and use
the **+** button in the toolbar to add more, for example:

1. An **Emote** action that plays `/wave`, with a line in its chat bubble.
2. A **Move** action to walk a few steps away.
3. A **Wait** action of a few seconds.

Actions run from top to bottom, and once everyone is done, the scenario starts over. The
[Actions](Actions) page describes each of them.

### Step 4: Save

Click **Save & Close**. Your actor appears within a second or two and starts doing its thing.

Nothing you change in the editor shows up in the world until you save. To keep the editor open
while you try things, use **Apply** instead.

## The server info bar

ARRP adds an entry to the server info bar at the top of the screen: a boxed **S** followed by the
number of scenarios currently running in your area. Hover over it to see how many scenarios and
actors are loaded, and click it to open the plugin window. More on it in
[Settings](Settings#the-server-info-bar-entry).

## Where to go from here

- [Scenario Editor](Scenario-Editor) explains how a scenario is put together.
- [Scenario Conditions](Scenario-Conditions) let a scenario run only at night, in the rain or by
  chance.
- [FAQ](FAQ) answers the usual questions, like why nobody else can see your actors.
