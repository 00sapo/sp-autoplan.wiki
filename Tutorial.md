# AutoPlan Tutorial (Flow)

This tutorial installs AutoPlan, creates 5 example tasks, and walks through the plugin options as you use them.

## 1) Download and install

1. Download `sp-autoplan-plugin.zip` from the latest GitHub release.
2. In Super Productivity open `Settings > Plugin > Choose Plugin File` and select the zip.
3. Enable AutoPlan.
4. Open AutoPlan via the wand icon in the header, or `Ctrl+Shift+A`.

<img width="800" alt="Screenshot From 2026-02-10 23-43-36" src="https://github.com/user-attachments/assets/b3cdfdf9-8121-4a4f-bc3f-e90517947e5f" />
<img width="600" alt="immagine" src="https://github.com/user-attachments/assets/9186d1bd-f06c-42b8-92bb-0a138ce28181" />

## 2) First launch: what the buttons do

At the top of AutoPlan you always have three core actions:

- `Dry Run`: compute a schedule preview only (no task changes).
- `Apply Schedule`: actually schedules tasks (updates planned times and may split tasks into blocks).
- `Clear All Planning`: merges split tasks back and clears planned times from schedulable tasks (fixed tasks stay intact).

Use `Dry Run` first while tuning settings.

<img width="400" alt="immagine" src="https://github.com/user-attachments/assets/48eada0a-269b-43f1-9b44-c6bcbe00163e" />


## 3) Assign importance/urgency (Eisenhower matrix) using tags

Super Productivity has no dedicated priority field, so AutoPlan uses tags/projects + formulas to compute urgency. A practical way is using the Eisenhower matrix that Super Productivity already provides in the "Board" utility.

<img width="800" alt="immagine" src="https://github.com/user-attachments/assets/e7455854-0e39-44f0-839e-68a8b6966f17" />

We will also need a "later" tag, so add it in the left sidebar.

Now configure tag boosts:

1. Open the `Tags and Projects Settings` tab.
2. Under `Tag Priority Boosts`, add the following and click on "Save Settings" at the bottom of the sidebar

<img width="300" alt="immagine" src="https://github.com/user-attachments/assets/4490eee7-3876-4c65-818d-275c3cfd2438" />

These boosts become part of each task's total priority score.

Optional: in the same tab you can also set `Project Priority Boosts` (useful if an entire project should float to the top). For this tutorial you can leave it empty, or add something small like `AutoPlan Tutorial` = `+2`.

Use `Reset to Defaults` if you want to undo experiments, then re-apply your boosts and `Save Settings`.

<!-- Screenshot: Tag Priority Boosts table filled -->

## 4) Create the demo project and 5 tasks

Create a project named `AutoPlan Tutorial` and add these five tasks.

Important rule: AutoPlan only schedules tasks with a time estimate. Tasks without an estimate are skipped.

### Task 1: short

- Title: `Inbox cleanup`
- Estimate: `20m`

### Task 2: long (will be split)

- Title: `Write quarterly report`
- Estimate: `6h`

AutoPlan splits long tasks into blocks based on your block size. If split suffix is enabled, blocks are named like `Write quarterly report <I>`, `<II>`, ...

### Task 3: has a deadline (in notes)

- Title: `Client proposal`
- Estimate: `2h`
- Notes: `Deadline: 2026-02-12`

AutoPlan reads deadlines from task notes (because Super Productivity uses the same field for scheduling and due dates). Supported examples:

- `Deadline: 2026-02-12`
- `Deadline: Feb 12, 2026`
- `Deadline: 02/12/2026` (MM/DD/YYYY)
- `Deadline: 12/02/2026` (DD/MM/YYYY if day > 12)

### Task 4: subtasks + tags (inheritance demo)

- Parent title: `Website refresh`
- Parent tags: `important`, `urgent`
- Subtasks (set estimates on each subtask):
  - `Audit pages #p2` (45m)
  - `Update hero copy #p1` (45m)
  - `Review CTA #l1` (30m)

Keep the tags on the parent. AutoPlan considers inherited/parent tags during priority calculation so subtasks follow the parent's intent.

I suggest using tags like `p1`, `p2`, and `p3` to manage dependencies. We will see how later in this tutorial. For now, let's add them to the above tasks.

### Task 5: impossible task (20h, deadline today)

- Title: `Full data migration`
- Estimate: `20h`
- Notes: `Deadline: 2026-02-10` (today)
- Tags: `urgent`

This exists so you can see how AutoPlan warns about missed deadlines.

<img width="800" alt="immagine" src="https://github.com/user-attachments/assets/dfabc0d8-472a-45d7-a73e-12d44b285dbb" />

## 5) Add dependency tags and special tags (also in Tag Priority Boosts)

Still in `Tag Priority Boosts`, add these recommended helpers:

| Tag | Boost | Why |
| --- | --- | --- |
| wait | -100 | Keep blocked work out of the schedule |
| l1 | -1 | Small deprioritization nudge |
| l2 | -2 | Stronger nudge |
| l3 | -3 | Strongest nudge |
| p1 | +1 | Small prioritization nudge |
| p2 | +2 | Stronger nudge |
| p3 | +3 | Strongest nudge |

You will need to add them to the tag lists, and then open the Autoplan sidebar, otherwise they Autoplan will not be able to see them.

Also, remember clicking on "Save Settings" once you have made your modifications.

How to use them in practice:

- If `Write quarterly report` depends on someone sending data, add `wait` until the dependency is resolved.
- If you have two tasks and want A to happen before B, put `l1/l2/l3` on B (or `p1/p2/p3` on A) rather than constantly editing estimates or moving things manually.

Special tag: `fixed`

- Create a tag named `fixed`.
- Later you'll select it as the `Do Not Reschedule Tag` so meetings/appointments keep their times.

Click `Save Settings`.

<img width="300" alt="immagine" src="https://github.com/user-attachments/assets/ae4b39bb-74a5-4f75-80f7-dfcb3d0f35cf" />

## 6) Configure block splitting and planning horizon (Other settings tab)

Open the `Other settings` tab and set:

- `Preferred Block Size (minutes)`: controls how big each scheduled chunk is (e.g., 120 means a 6h task becomes ~3 blocks).
- `Minimum Block Size (minutes)`: leftover time smaller than this is not used.
- `Planning Horizon (days)`: how far ahead AutoPlan is allowed to schedule.
- `Add Roman numeral suffix`: keeps split tasks readable (`<I>`, `<II>`, ...).
- `Auto-run on startup`: if enabled, AutoPlan reschedules when Super Productivity starts (recommended only after your settings are stable).

For the tutorial, defaults are fine (block size 120, min 30, horizon 30, suffix enabled).

Click `Save Settings`.

## 7) Define your schedule: Work Schedule, Days Off, and Time Maps

AutoPlan needs to know when it is allowed to place blocks.

### 7.1 Work Schedule + Days Off (quick global setup)

In `Other settings`:

- `Workday Start Hour` and `Workday Length`: your default daily window.
- `Days Off`: days where AutoPlan schedules nothing.

Click `Save Settings`.

### 7.2 Time Maps (best practice for work vs personal)

Open the `Time Maps` tab.

- `Time Maps`: define weekly windows per map.
- `Default Time Map`: used when nothing else matches.
- `Project Time Map Assignments`: route a project to a specific map.
- `Tag Time Map Assignments`: route tasks with a tag to a map (a task can match multiple mapped tags).

Example (optional, but recommended):

1. Add a time map called `Evenings` (e.g., Mon-Fri 19:00-22:00).
2. Add a tag `personal`, close and re-open Autoplan's sidebar (remember saving settings first!) and assign it to `Evenings`.
3. Tag `Website refresh` with `personal` to keep it out of work hours.

Click `Save Settings`.

<img width="300" alt="immagine" src="https://github.com/user-attachments/assets/c3e3d700-6aa1-4c02-9232-b6e44492f75a" />

## 8) Tune how priority is computed (Priority formulas tab)

Open the `Priority formulas` tab. These formulas add priority based on task characteristics; weights scale the impact.

- `Duration Formula`: decide whether short tasks or long tasks get an advantage.
  - `inverse` favors short tasks (quick wins).
  - `linear` favors long tasks.
  - `log` is a moderate middle ground.
- `Oldness Formula`: decides whether older tasks gain urgency over time.
- `Deadline Formula`: increases urgency as a deadline approaches.

For this tutorial:

- Keep `Deadline Weight` fairly high so the deadline and impossible-deadline tasks surface.
- If you like clearing small items first, set `Duration Formula` to `inverse`.

Click `Save Settings`.

<img width="400" alt="immagine" src="https://github.com/user-attachments/assets/6fd9e9ff-aad1-4371-9ba1-5ee2036e85ec" />

## 9) Configure fixed tasks and calendar protection (Other settings tab)

Go back to `Other settings`:

- `Do Not Reschedule Tag`: select your `fixed` tag.
  - Any task with this tag keeps its planned time and AutoPlan schedules around it.
- `Treat iCal tasks as fixed`: keeps imported calendar events immovable.
- `Exclude backlog tasks`: if enabled, tasks in a project's backlog are not scheduled.

Click `Save Settings`.

## 10) Dry Run: read the schedule preview and the priority list

Now click `Dry Run`.

What to look at:

1. `Task Priorities` tab: tasks sorted by computed priority score.
   - Use `Refresh Priorities` if you changed tags/boosts and want to re-check the ordering without applying a schedule.
2. `Schedule Preview`: the blocks that would be scheduled, with times.
3. Deadline warnings: the `Full data migration` task should trigger a warning because it cannot fit before today's deadline.

This is the key workflow: tune tags/projects/formulas/time maps, then re-run `Dry Run` until the preview matches your intent.

We now can preview the priority list:
<img width="300" alt="immagine" src="https://github.com/user-attachments/assets/d27e021a-e924-4e6b-908c-42ac15b4ae00" />

Once run "dry schedule", we can notice an alert about a missed deadline:
<img width="986" height="674" alt="immagine" src="https://github.com/user-attachments/assets/ddae3d4a-d2fe-474e-afd5-5ad98dac984c" />

And below the priority list we now have the schedule preview:
<img width="300" alt="immagine" src="https://github.com/user-attachments/assets/8730bceb-c7f4-4a71-acf7-914c304a3c32" />

## 11) Apply Schedule

Click `Apply Schedule`.

What changes in your tasks:

- Tasks receive planned times and appear in the planner/timeline.
- Long tasks may be split into multiple scheduled blocks.
- Fixed tasks (tagged `fixed`) keep their existing schedule.

<img width="800" alt="immagine" src="https://github.com/user-attachments/assets/56a564db-ce48-479e-a08e-c0f2984ea4c7" />

<img width="800" alt="immagine" src="https://github.com/user-attachments/assets/1bd4e598-244e-49f8-b563-5908c8faa160" />


## 12) Managing splits and re-planning

AutoPlan is designed for re-runs. Two tools make that safe:

### 12.1 Manage Split Tasks

Open `Manage Split Tasks` and click `Refresh Split Groups`.

- You can merge splits back into a single task.
- Time estimates from incomplete splits are summed.
- Completed splits are removed.

Use this if you want to change the block size, change tags, or you finished faster/slower and want to re-plan cleanly.

### 12.2 Clear All Planning

If you want a full reset before re-running:

- Click `Clear All Planning`.
- It merges split groups and clears planned times from schedulable tasks.
- Fixed tasks stay planned, so they keep reserving time.

Then run `Dry Run` again and `Apply Schedule`.

## 13) Quick rules of thumb

- Always estimate tasks you want scheduled.
- Use `urgent`/`important`/`later` to encode Eisenhower decisions.
- Use `wait` (-100) for blocked tasks.
- Use `l1/l2/l3` and `p1/p2/p3` for lightweight dependency nudges.
- Use time maps to prevent work/personal overlap.
- Always `Dry Run` before `Apply Schedule` when changing settings.
