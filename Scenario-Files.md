# Scenario Files

Each scenario is stored as a single file on your computer. This page covers where they live, how to
share and back them up, and what happens when you edit them by hand.

## Where they are stored

```
%APPDATA%\XIVLauncher\pluginConfigs\ARealmRepopulated\Scenarios\
```

The quickest way there is the folder button in the header of the **Scenarios** tab, which opens it
in Explorer.

Every scenario is one `.json` file with a random name like
`0a28eebc-b90a-454a-afe8-c8caf0a20846.json`. The title lives inside the file, so the file name does
not matter, and you can rename files freely. ARRP reads every `.json` file directly in that folder,
but not in folders below it.

A file holds everything ARRP needs: the location, the settings, the conditions, and every actor with
its appearance and actions.

## Sharing a scenario

There are two ways to hand a scenario to someone else.

**As text, through the clipboard**

1. Open the scenario in the editor and click **Export to clipboard** at the bottom left.
2. Paste the text wherever you like: a message, a forum post, a text file.
3. The other person creates a new scenario with **+**, clicks **Import from clipboard**, and saves.

**As a file**

Send the `.json` file. The other person drops it into their scenario folder, and it shows up in the
list right away.

### The location travels along

A scenario keeps the area it was made in. That is fine for a city or a field, but a scenario made in
a house only runs in that exact house, on that world. After importing one, open the scenario title
in the outline and click **Set to Current Location** while standing where it should run.

### Duplicating a scenario

There is no duplicate button in the list. Copy the file in Explorer, or go through the clipboard:
export the scenario, click **+** for a new one, import, and save. Either way, change the title so you
can tell them apart.

A copy that is switched on runs next to the original, so you see the same actors twice until you
change or turn off one of them.

## Backing up and restoring

Copy the whole `Scenarios` folder somewhere safe. To restore, copy the files back. ARRP notices the
new files on its own.

It is worth doing before trying a new plugin version: when a version changes how scenarios are
stored, older files are upgraded in place, and the original is not kept. See
[Older scenarios](#older-scenarios).

Deleting a scenario in the plugin window removes the file for good. It does not go to the recycle
bin.

## Editing files by hand

ARRP watches the scenario folder. When a file is added, changed or deleted, the change is picked up
within a moment. With [Auto load scenarios](Settings#auto-load-scenarios) on:

- **Added or changed:** the scenario restarts from the beginning with the new content.
- **Deleted:** its actors disappear.

Only that one scenario is affected. The same happens when you save in the editor or tick the
checkbox in the list. With the option off, the list still updates, but the running scenarios stay
as they are until you reload.

If a file stops working after a hand edit, it is usually broken JSON: a missing comma or quote. The
file then moves into a **Broken files** folder at the top of the scenario list. Hover the red
warning sign next to it for the reason. Its actors are taken away, the same as for a deleted file,
and the scenario cannot be opened in the editor. Save the fixed file and it returns to its place.

The rescan button in the **Scenarios** tab reads the whole folder again from scratch and restarts
the scenarios of the area you are in, the same as `/arrp reload`.

## Older scenarios

Every scenario file carries a version number. When ARRP finds a file from an older plugin version,
it upgrades the file and saves it right away, so you do not have to do anything.

The upgrade replaces the old file, so if you want to go back to an older plugin version later, keep
a backup. Files from a newer plugin version are left alone.

Text imported from the clipboard is upgraded the same way, so exports from an older version come out
right as well.

## Troubleshooting

**A scenario file does not show up in the list.**
Check that it ends in `.json` and sits directly in the `Scenarios` folder. If it does, look in the
**Broken files** folder at the top of the list: the warning sign there tells you what is wrong with
the file.

**An imported scenario does not start.**
It still points at the place it was made. Use **Set to Current Location** in the editor. See
[Scenario Editor](Scenario-Editor#the-location).
