# MuseCuts: Two-Way Integration Between Muse and iPhone Shortcuts

Version: 1.2.7
Created: 2026/12/10
Updated: 2026/12/14
Status: Plan document.
Notation: "Verified" means confirmed on a real device; "proposal" means not yet decided. For privacy, proper nouns such as personal names and hospital names are omitted.

## 1. Purpose and Problem


Time-based automations in iPhone Shortcuts can only be set to fixed times chosen in advance.

- You cannot make one fire "every N minutes"
- Irregular times, or times that change depending on conditions, are hard to handle
- Focus modes, the usual workaround, can be toggled in one-minute increments and can serve as a trigger, but they conflict with other Focus modes and compete with their intended use

So instead, leave the decision of when and what to an external AI agent (Muse), and let the iPhone side simply receive a notification and act on it. In addition, provide a return path for passing data from the iPhone back to Muse, so the exchange works in both directions.

We call this whole mechanism "MuseCuts." Many apps and services related to Shortcuts are named "~Cuts," like JellyCuts; this is a coined name for the Muse version of that idea.

## 2. Overview of the Mechanism

What we use is the "Notification" automation in Shortcuts. The key point of MuseCuts is to use a notification automation, not a time automation, as a general-purpose firing point.

![Two-way integration overview](musecuts-en.png)

### 2.1 Outbound: Muse → iPhone

```
The user asks Muse
  ↓
Muse registers a task (a scheduled job)
  ↓  Any time, interval, or condition is fine. Irregular is fine too
At that time, Muse sends a message with a dedicated tag
  ↓  (Messages sent as tasks are what become push notifications)
The iPhone receives a notification from the Muse app
  ↓
The Shortcuts notification automation fires
  (trigger: a notification from the Muse app)
  ↓
It branches based on the tag in the notification body and runs the intended shortcut/action
```

Key points:

- In principle, one automation on the iPhone side is enough. You do not need to mass-produce one per time of day
- Both the timing and the message body can be decided freely on the Muse side. The body can be different every time
- Muse can do preprocessing in advance (checking calendars, email, weather, and so on, making judgments, formatting) and pass the result in the message body
- Operational suggestion: create a dedicated side chat for managing MuseCuts requests, tasks, and tags (the author actually does this). It keeps them separate from the main chat and easy to trace later

### 2.2 Return Path: iPhone → Muse

See §8 for details. In brief, there are three options, chosen by use case.

- Send directly in chat (manual, fastest)
- Copy to the clipboard, open the target chat via a URL scheme, and paste (semi-automatic)
- Write to Google Drive via Shortcuts + GAS, and have Muse read it (can run unattended)

### 2.3 Two-Way Operation Complete (Verified)

As of 2026/12/10, the exchange in both directions is working end to end.

- Outbound: at Muse's discretion (any time, condition, or processing result), via the notification automation, make the iPhone perform various actions
- Return: on the iPhone side, use Shortcuts and GAS to send data and the like to Muse

## 3. Prerequisites

- Install the Muse app on the iPhone and turn notifications on
- The "Notification" automation must be available in Shortcuts (specifying the app = Muse). Notification automations are available on iOS 27, iPadOS 27 and later
- To make sure trigger messages reliably become push notifications:
  - Do not leave Muse open on a PC (it may decide you are viewing on PC and suppress the push to the iPhone)
  - Keep the Muse app on the iPhone in the background (do not leave it open)
- If using the GAS-based return path, Google Drive must be connected to Muse, and you must be able to deploy GAS

## 4. Outbound Specification (Muse Side)

### 4.1 Message Format

The notification is not something a human reads; it is a machine-facing payload that Shortcuts reads.
Include no title or explanatory text; send only the tag and the data part, on a single line.

```
musecuts-category data
```

With no branching, use `musecuts data`; omitting the data part is also fine (`musecuts-category` alone).

Category examples confirmed in practice (2026/12/12):

- `musecuts-open ChatGPT` ? launch the app named in the data part
- `musecuts-run BatteryChecker` ? run the Shortcuts recipe named in the data part
- `musecuts-memo` ? append to a designated note, prompting for input ("Ask for Input")
- `musecuts-memo hogehoge` ? automatically append the data part as text to a designated note

Notes (measured):

- Even if you send line breaks, they are collapsed into half-width spaces in the notification body. The format assumes a single line; use half-width spaces and explicit symbols as delimiters
- If the tag is on a line by itself (e.g. a line containing only `#musecuts-open`, followed by a line break), the leading `#` disappears in the notification body. Write the tag and the data part on the same line
- Add each command as a standalone task, following the syntax. Extra strings mixed in interfere with parsing
- If a request contains a syntax error, Muse presents a corrected version, and the task is added only after the user chooses it (never fix it silently and send)
- Long notifications tend to have their tail cut off in the display, but since the body is read by Shortcuts, the display truncation itself does not matter

### 4.2 Tag Conventions

- The reason for including a dedicated tag is so the notification automation can identify "this is a dedicated message sent from Muse." If it cannot be distinguished from Muse's ordinary notifications, false triggers cannot be prevented
- For that reason, always include the dedicated tag in trigger messages. Do not include it in ordinary replies
- Once this reason is clear, the value of attaching categories to branch, as in `musecuts-weather`, should also be properly understood
- Place the tag early (preferably at the top) so it can be reliably picked up in the notification body
- One tag per message (proposal)

#### Tips: The filter is fixed to "contains," so make the standard tag a prefix

In the current notification automation specification, the body filter is fixed to "contains." Only partial matching is possible, but we can take advantage of that.

- Standard tag: `musecuts`
- Weather-related: `musecuts-weather`
- For passing primary data (the research results themselves) from Muse: `musecuts-muse`

That is, attach a category/attribute after the standard tag.

- If the automation-side filter is set to "contains `musecuts`," all of the above fire from a single automation
- Then, inside the shortcut, look at the full tag and filter further to branch the processing (two-stage filtering)
- Even as categories increase, there is no need to increase the number of automations

Note: `#test` was used in the initial verification. Keep that for testing, separate from the tags used in actual operation.

### 4.3 How to Specify Times (Examples)

Do not fix the specification method to just one. To allow choosing according to purpose, we list as many methods as come to mind. Readers may use these examples as a reference and specify times in their own way.

As a premise, because this is not the intended use, the times split into three and do not coincide. The specified time, the time Muse actually sends, and the time the iPhone receives it and actually notifies are all different, and how they drift varies each time (see §6 for how much they drift). Therefore, depending on the purpose, you need to decide in advance whether to "leave it as is (tolerate the drift)" or "adopt an offset (send early) to reduce outliers as much as possible."

Common ideas:

- The "target time (when you want the shortcut to run)" and the "send time (when Muse sends)" are different things. If sending early, write the difference
- Wording that does not pin down the date (just "evening" or "7 o'clock") is ambiguous. It becomes precise if the date can be fixed by one of: the date, the day of the week, or 24-hour notation
- If Muse finds it confusing, it checks with the user before adding the task. If there is no problem, it adds it without checking (include this checking rule itself in the fixed-text template)

#### A. Absolute date and time (once)

```
Date/time: 2026/12/11 (Fri) 07:30:00 (Japan time)
```

- The most precise. The day of the week can be used to cross-check the date (if they disagree, it can be confirmed)

#### B. Date + time (no seconds)

```
Tomorrow at 07:30
2026/12/11 07:30
```

- For uses that do not need seconds. Within the same day, "today at 19:00" is fine too. If a past time is specified, check

#### C. Relative specification (from now)

```
7 minutes from now
120 seconds from now
1 hour 30 minutes from now
```

- For experiments and short durations. If keeping it for reproduction, Muse rephrases it as an absolute date/time and includes it in the confirmation

#### D. Multiple times with irregular intervals

```
Target times: 7:00, 7:10, 7:12 / send each 1 minute before its target
```

- This way of writing is fine. Listing them comma-separated conveys even irregular intervals
- If the date is not today, put the date first (e.g. `2026/12/11 Target times: 7:00, 7:10, 7:12`)
- They are split into separate one-shot tasks per time. If the body or tag differs per time, write the correspondence one time per line

```
Target time: 7:00 Tag: musecuts
Target time: 7:10 Tag: musecuts-weather
```

#### E. Evenly spaced repetition

```
From 07:30, every 10 minutes, 5 times
From 09:00, every hour, until 17:00
```

- Write the start, interval, and count (or end time) as a set. "Every 10 minutes" alone does not determine when it ends

#### F. Periodic specification (recurring tasks)

```
Every day 07:30
Every Friday 18:00
Every Mon/Wed/Fri 07:30
Weekdays only 08:00
1st of every month 09:00
```

- Keep things used over the medium to long term as recurring tasks, and edit them as needed

#### G. How to write sending early (send offset)

```
Target time: 08:00 / send 1 minute before the target
Target time: 08:00 / send 20 seconds before the target
Target time: 08:00 / no offset (send at 08:00)
Target times: 7:00, 7:10, 7:12 / send each 1 minute before its target
```

- With multiple times, writing "each" applies the same offset to all of them
- To vary the offset per time, write it together with each time

#### H. Times Muse decides by judgment

```
30 minutes before the next appointment starts
Check tomorrow's weather; if rain, at 07:00, if sunny, at 08:00
```

- Write the time to check and how to decide the notification time separately. This is for passing results processed on the Muse side, so the specification is longer than a simple time specification

#### Fixed-text templates (for Shortcuts recipes)

- When embedding this in a Shortcuts recipe, rather than writing the above specification every time, it is easier to use if it is templated as fixed text and the user mainly enters just the "target time" as needed
- Things to put in the fixed text (proposal): the tag, the destination, the body format, and the checking rule "if it is confusing, check before adding the task; if there is no problem, add it without checking"
- However, whether the body is fixed text or text Muse composes at send time is decided by the purpose each time. Trying to satisfy both with a single recipe/prompt is inefficient, so separate them by purpose

#### G. Concrete Message Examples for Muse

Writing the command itself separately from the sending instructions makes it easy for Muse to grasp.
Put the command alone on one line, and the timing (immediate/scheduled, time, cleanup) on separate lines.

![Example exchange: sending a command as an immediate task, deleted after 1 minute](s02.png)

Immediate notification example:

```
musecuts-open ChatGPT
Send it as an immediate task, and delete the task after 1 minute
```

Scheduled notification (absolute date/time) example:

```
musecuts-open ChatGPT
Send it as a standalone task at 2026/12/14 07:00
```

Relative specification example:

```
musecuts-run BatteryChecker
Send it as a standalone task 10 minutes from now, and delete the task when done
```

Multiple times example:

```
musecuts-memo yyyy-MM-dd HH:mm:ss
Target times: 7:00, 7:10, 7:12 / send each 1 minute before its target
```

Evenly spaced repetition example:

```
musecuts-open ChatGPT
Send it as standalone tasks every 10 minutes from 07:30, 5 times
```

### 4.4 Task Types and Cleanup

- Recurring tasks: they remain. Keep medium- to long-term ones like a time signal as they are, and edit them as needed
- One-shot tasks: they seem to disappear from the list after running (observed 2026/12/09, to be confirmed)
  - Specifying multiple irregular times splits them into separate one-shot tasks per time
- For disposable tasks, you can also delete them after some time has passed so they do not clutter the activity list
- However, if nothing is said, whether a disposable task is deleted automatically remains ambiguous. If it is clearly disposable, we propose explicitly requesting the deletion itself when asking, e.g. "delete the task when it's done." That way you avoid needless anxiety later when looking at the task list and thinking "there's something I don't remember"
- Conversely, for tasks you keep, we propose giving them a name that shows they belong to MuseCuts (e.g. prefix the task name with `MuseCuts:`). When you look back later, the purpose and origin are clear at a glance

## 5. Outbound Specification (Shortcuts Side)

1. Create an automation. The trigger is "Notification," the app is Muse, and the body filter is "contains `musecuts`"
2. Get the notification body
3. Branch based on the full tag
   - If there is no tag, do nothing
   - Branch the processing with category-tagged tags such as `musecuts-weather`
4. Run the intended processing
   - Example (verified): re-notify the notification body
   - Practical examples (2026/12/12): launch an app with `musecuts-open`, run a recipe with `musecuts-run`, append to a note with `musecuts-memo`
   - Applications: alarms, music, home appliance control, and other on-device processing

Verified: the flow of creating a timed task in Muse → notification automation → re-notifying the notification body was an unqualified success (2026/12/09).
On 2026/12/12, we also succeeded in practice at opening an app without touching the iPhone, using a message from Muse.

### Receiver Recipe: MuseCutsCore

This plan assumes the use of the receiver recipe MuseCutsCore.
MuseCutsCore is a base recipe that separates the dispatch (branch category) and the data from the fixed-format message; you add your own branches after that.
It is distributed on RoutineHub: https://routinehub.co/shortcut/27323/

## 6. Measured Data (2026/12/09?10, in the verifier's environment)

### 6.1 Ten tests at one-minute intervals (16:40?16:49)

- Message times on the Muse side: +1 to +6 seconds from schedule, median +2 seconds, no misses
- Notification reception on the iPhone side: +10 to +40 seconds from schedule, median about +20 seconds by feel

### 6.2 Irregular-time tests

- Four times: 1 minute, 120 seconds, 7 minutes, and 500 seconds from the present; all arrived without problems

### 6.3 Twenty-seconds-early test

- Reserved to send 20 seconds before the target. Arrival in chat varied: 15?16 seconds before the target, 6 seconds after, 12 seconds before, and so on
- Sending 20 seconds early is "better than not doing it," but in some cases there is a difference of about a minute

### 6.4 Return path (GAS) test

- On 2026/12/10, succeeded all the way from Shortcuts → GAS → Drive → Muse reading it
- Example of what Muse could read: the tag `#SHORTCUT-OUT`, the message, a numeric value, and the creation time all matched what was sent

### 6.5 URL scheme tests

- Opening a specific chat with `hatch://thread/<chat ID>`: confirmed on a real device
- Opening a space with `hatch://s/<space slug>`: confirmed on a real device

### 6.6 Reliability and variation

- In the tests so far, there has not been a single case that failed to arrive (a miss)
- Arrival in chat (processing on the Muse side) is relatively stable, but push notifications to the iPhone vary more. The age (performance) of the device, the network environment, waking from sleep, and the like seem to be involved

## 7. Thinking About Precision (by Purpose)

- Reminders where being early is fine: send 20 seconds to 1 minute early
- Things where being late is a problem: send 1 minute early
- Things where both early and late are a problem: send 1 minute early, include the target time in the body, and have the Shortcuts side wait until the target time ? a two-stage approach (proposal, not implemented)
- Interval guidelines: every minute is difficult. Every 10?20 minutes is within tolerance; every 1?2 hours, the error is almost negligible

## 8. Return Path Specification (iPhone → Muse)

Currently, Muse's Shortcuts actions have no input field for passing text directly. What exists is centered on launching: Open Muse / Create new chat / Dictate and send / Open Muse Camera / Start a call / Toggle microphone, and so on. For that reason, choose the return path from the following options.

### 8.1 Comparing the options

| Method | Ease | Automation | Suited for |
| --- | --- | --- | --- |
| Open a chat in Muse and send a message | Fastest (if manual) | Not possible (a person sends it) | Things you want to ask on the spot |
| Clipboard + URL scheme (hatch://thread/...) | Copy, open the target chat directly, and paste | Semi-automatic (pasting and sending are manual) | When the destination chat is decided |
| Shortcuts + GAS → Drive | The heaviest initial setup (deployment, SECRET) | Possible (can send unattended from an automation) | When you want to pass processing results or logs to Muse without human involvement |

- For the return path, simply sending in chat is often faster. The clipboard and URL schemes cover a considerable range
- Even so, the reason to keep the GAS route is that it is the only option that can send automatically, unattended. Presenting the options itself has meaning

### 8.2 How the GAS route works, and what to decide

For the GAS route, we do not distribute concrete code here. Its form changes depending on how parameters are taken, so the natural flow is to decide the specification in consultation and have each person create and implement the GAS they want together with their own Muse. Here we explain only the concepts needed for judgment.

Mechanism:

1. Create a folder in Google Drive dedicated to handoffs between Muse and Shortcuts. GAS writes files here, and Muse reads here. The folder is used together with a marker for telling GAS "which folder to write to" (the folder ID)
2. Shortcuts sends data to the URL of the GAS web app (POSTs it)
3. GAS receives it and leaves it as a file in the dedicated folder
4. Muse reads that file

Meaning of the terms that come up:

- Passphrase (SECRET): anyone who knows the web app URL can call it. So you decide on a "passphrase" separate from the URL, and accept only submissions where the passphrase matches ? that is how it is protected. Put the same value on both the GAS side and the Shortcuts side. Making it reject submissions while still at its initial value is safer, but in exchange, if you skip the step of "putting the same passphrase in both," submissions get rejected. What we actually stumbled on in verification was exactly this handling
- Folder ID: the identifier for pointing to the dedicated folder above. Specifying by ID, not by the folder's name, is the reliable way

Specifications to decide in consultation (also related to §11):

- What to pass (parameters): some people only need something like a log, where just the date/time is enough. Others want to pass data properly, such as tags, messages, and numeric values. It is completely different depending on the purpose
- File form: create a new file on each submission, or append logs to a single file. Some people care about file names
- Handling duplicates: whether a mechanism is needed to avoid double-recording when the same submission arrives twice (such as attaching an identifier)
- Passphrase operation: whether to attach one, and if so, how to manage it

Overview of the implementation flow (after the specification is decided):

1. Prepare a bridge script in the GAS project, following the decided specification
2. The first time, run a process that accesses Drive once, and complete the authorization
3. Deploy it as a web app (execute as yourself; access: anyone). If you change the script, create a new deployment
4. On the Shortcuts side, use "Get Contents of URL" to send the decided parameters

Notes:

- GAS web apps occasionally are slow the first time or time out. On the Shortcuts side, it is reassuring to include a branch that, if the return value is not success, waits once and resends
- Do not publish the web app URL or the passphrase

### 8.3 URL schemes (auxiliary)

- The scheme is `hatch://` (unofficial; from a summary by a volunteer on X, as of December 2026. The only one confirmed in official documentation is `hatch://search`)
- `hatch://search`, `hatch://search?q=`, `hatch://thread/<ID>`, `hatch://s/<space slug>`, and so on are centered on opening things; no parameter for sending text has been confirmed
- Even if input is not possible, being able to open the target chat or space directly is plenty convenient
- Concrete example of use: create the needed message in Shortcuts and copy it, open the specific chat (or space) with the URL scheme, and paste it there to send. This saves the trouble of finding the destination, leaving only the copy-paste step

## 9. Limitations, Notes, and Privacy

- Do not expect second-level accuracy (§6, §7)
- The notification body can be displayed on the lock screen and the like. Do not put personal or confidential information in the body
- The URL scheme is unofficial, and its behavior may change with Muse updates. There is also a verification report that many `hatch://` links did not open on the Mac version
- Do not publish the GAS web app URL or `SECRET`. The design assumes anyone who knows the URL can call it, and protects it with `SECRET`
- Avoiding false triggers: if Muse's ordinary messages (suggestions, reports, etc.) contain the filter word itself, the notification automation may fire unexpectedly. As a countermeasure, agree that when Muse refers to this mechanism in ordinary messages, it writes the name without the final s (e.g. musecut) and treats it internally as the full name. The actual filter word is used only in standalone command task messages

## 9.5 Return path: sendMuseCuts

This plan mainly covers the outbound path (Muse → iPhone). The return path (iPhone → Muse) is handled by sendMuseCuts, which writes to Google Drive via GAS for Muse to read. With both paths together, it becomes two-way integration in the true sense.

sendMuseCuts plan:
- Japanese: https://github.com/thetheorier/sendmusecuts/blob/main/sendMuseCuts-plan.md
- English: https://github.com/thetheorier/sendmusecuts/blob/main/sendMuseCuts-plan.en.md

## 10. Steps for Readers to Reproduce with Their Own Muse (Minimal Configuration, Proposal)

1. Install the Muse app on the iPhone and turn notifications on
2. In Shortcuts, create an automation triggered by Muse notifications, with a minimal configuration of just tag detection and re-notification
3. Ask your own Muse to send a tagged test message at a specified time
   - Example: "Tomorrow at 10:00, send just: musecuts"
4. If the notification arrives on the iPhone and the automation fires, it is a success
5. Once it works, expand the tags and processing to your own uses. If you need the return path, choose from the options in §8
6. Tell your Muse the URL of this plan's repository and ask it to check for updates, so you notice when a new version comes out. Not everyone will think of this, so it is noted here

## 11. Things for Each User to Work Out with Their Own Muse

The following are not things to decide uniformly in a shared plan document. That is because they truly vary by person and by purpose. Rather than lining up examples and imposing them, it is better for each individual to work them out with their own Muse; this is presented as that kind of proposal.

- Operational tags: there is no need to force `musecuts`. The prefix idea in §4.2 is just one example; a tag that is easy for you to understand is fine
- Complex tasks: Muse can create and manage multiple spaces, and analyze and research files. Applications such as having it notify the iPhone of their progress or anomalies are conceivable
  - Example: the weather forecast can differ between what you saw the night before and early morning. Mornings are busy in various ways, so have it notify you if the weather, temperature, humidity, wind speed, and so on have changed by at least a certain amount compared with last night's forecast
  - Example: not limited to weather, uses where information up to last night and morning information are organized and conveyed. As the amount of information grows, you may want to rely on the AI to organize it (how much to pass to Shortcuts and how much to settle with Muse's notification depends on the purpose)
- Two-stage approach (waiting on the Shortcuts side until the target time): not required. If each user feels the need, leave it to them
- Fixed-text templates: to be discussed between each user and their Muse. Preferences and purposes differ completely
- GAS specification: as in §8.2, what to pass, the file form (create each time / append to one file), file names, how to handle duplicates, and so on vary by purpose. The natural flow is to decide the specification in consultation and create and implement the GAS that person wants
- Whether one-shot tasks disappear after running: as in §4.4, this can be resolved by being considerate about explicitly deleting unneeded tasks
