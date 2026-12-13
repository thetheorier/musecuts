# MuseCuts

A two-way integration between Muse and iPhone Shortcuts.

- Outbound: Muse sends a scheduled message, and the iPhone notification automation fires a shortcut.
- Return: On the iPhone side, a shortcut plus Google Apps Script sends data back to Muse.

See the plan for details: [MuseCuts plan](MuseCuts-plan.md) / [MuseCuts 計画書](MuseCuts-1-0.md)

## Message format (outbound)

The notification is not meant to be read by a human; it is a machine-readable payload for the shortcut.
No title or explanation ? just the tag and the data, in a single line.

```
musecuts-dispatch data
```

With no dispatch: `musecuts data`. Data may also be omitted (`musecuts-dispatch` only).

Verified category examples:

- `musecuts-open ChatGPT` ? launch the app named in the data
- `musecuts-run BatteryChecker` ? run the shortcut named in the data
- `musecuts-memo` ? append to a designated note via "Ask for Input"
- `musecuts-memo hogehoge` ? append the data text to a designated note automatically

## Receiver recipe example (MuseCutsReceive v0.1)

Separating the dispatch and the data from the fixed-format message is the common part;
the branches after that (open / run / memo, etc.) are examples. Some parts,
such as which note to append to, are meant to be adapted to your own environment.

![MuseCutsReceive recipe](musecuts-receive-recipe.jpeg)
