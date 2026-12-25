# Weekly Task Calendar

A Windows console planner written in C for the Fundamentals of Programming course at Amirkabir University of Technology. Enter tasks in any order, and the planner inserts each one into its day’s schedule by start time. Search for a task across the week, or save the schedule under your name and pick it up in a later session.

## Try a Monday schedule

Choose **2 — New task** for each entry below. Monday is day `2`. At the prompts, enter the day, a single-word task name, and integer start and end times.

| Day | Task | Start | End | What happens |
| --- | --- | ---: | ---: | --- |
| 2 | Lunch | 12 | 13 | Adds the first task. |
| 2 | Lab | 9 | 11 | Inserts Lab before Lunch. |
| 2 | Review | 10 | 12 | Reports a time conflict with Lab. |

Choose **6 — Show task**. The Monday row shows the two accepted tasks in chronological order:

```text
| 2 (Monday):    | "Lab" (From: 9,To: 11) -> "Lunch" (From: 12,To: 13)
```

Now add `Lab` on Wednesday (day `4`) from `15` to `17`. Choose **4 — Search** and enter `Lab`. The search prints both days and their time ranges. Task names are case-sensitive and must be unique within a day.

## Build and run

From the repository root in Windows PowerShell, use MinGW GCC with support for the legacy C99 `gets` function:

```powershell
gcc -std=gnu99 main.c -o calendar.exe
.\calendar.exe
```

The program uses the Windows console headers `conio.h` and `windows.h`. At startup, enter a short profile name, such as `Demo`. At the main menu, press a digit followed by Enter. Days run from **Saturday (`0`) through Friday (`6`)**.

## Menu

| Key | Action |
| --- | --- |
| `1` | Display the built-in instructions. |
| `2` | Add a task to one day. The planner checks for a duplicate name or an overlapping time. |
| `3` / `5` | Delete or modify a task by day and name. Use the full name because both commands act on the first prefix match. |
| `4` | Search all seven days for an exact task name. |
| `6` | Display the weekly schedule. |
| `7` / `8` | Save or load the current profile’s schedule. |
| `9` | Quit. Save first to keep your changes. |

**Returning to a saved week:** Start the program from the same directory, enter the same profile name, and choose **8 — Load** before editing. For the profile `Demo`, **7 — Save** replaces `Demo.bin` with the schedule currently in memory. Use Load only after you have created a save file for that name.

## How the calendar works

[main.c](main.c) represents the week as seven singly linked lists, one per day. Each list starts with a sentinel node. Adding a task scans that day for conflicts, then links the new node before the first task with a later start time. A task can start exactly when another ends. Weekly search walks all seven lists and reports every exact name match.

Saving writes binary records in weekday order. Loading uses the saved day markers to rebuild each list and reconnect its nodes. Editing a task updates its existing node in place. To change a time and reapply the same conflict and ordering checks used for new tasks, delete the old entry and add it again.
