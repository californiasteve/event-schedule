# Shortcode reference

Convention Schedule has one shortcode:

```
[convention_schedule]
```

`[convention-schedule]` (with a hyphen) works the same way. Put it in a **Shortcode** block in the block editor, or a **Shortcode** widget in Elementor. Use straight quotes (`"`) around attribute values, not curly quotes.

With no attributes, the shortcode shows every published workshop using the defaults from **Workshops → Settings**. Any attribute you set overrides the setting for that page only.

## Examples

| What you want | Shortcode |
| --- | --- |
| Everything, using the admin defaults | `[convention_schedule]` |
| A page for one schedule | `[convention_schedule schedule="2026-convention"]` |
| One schedule as cards | `[convention_schedule schedule="2026-convention" layout="cards"]` |
| Grid with 12-hour times | `[convention_schedule layout="grid" time_format="12"]` |
| One category only | `[convention_schedule category="workshop"]` |
| One room only | `[convention_schedule room="Aspen 1"]` |
| Group by category | `[convention_schedule group_by="category"]` |
| Let visitors pick a schedule | `[convention_schedule show_schedule_filter="1"]` |
| No dropdowns or search, just the schedule | `[convention_schedule show_controls="0"]` |
| A compact list without descriptions | `[convention_schedule show_description="0"]` |
| Keep after-midnight events with the evening before | `[convention_schedule day_extension="02:00"]` |

### Several schedules on one site

Create a schedule for each convention under **Workshops → Schedules**, then give each one its own page:

```
[convention_schedule schedule="2026-convention"]
[convention_schedule schedule="2027-convention"]
[convention_schedule schedule="service-workshops"]
```

A workshop assigned to one schedule only appears on pages for that schedule. To put all schedules on one page with a dropdown to switch between them, use `[convention_schedule show_schedule_filter="1"]`.

## Layouts

### Table

`[convention_schedule layout="table"]`: one table per day, with time, session and room columns.

![Table layout](screenshots/front-table.png)

### Cards

`[convention_schedule layout="cards"]`: a card for each workshop, three across on wide screens and one per row on phones.

![Card layout](screenshots/front-cards.png)

<img src="screenshots/front-mobile.png" alt="Card layout on a phone" width="300">

### Grid

`[convention_schedule layout="grid"]`: a timetable for each day, with a column for each room and a row every 15 minutes. The grid always groups by date, so the Group By dropdown is hidden.

![Grid layout](screenshots/front-grid.png)

## Attributes

"Setting" means the value under **Workshops → Settings** is used when the attribute is left out.

### What to show

| Attribute | Values | Default | What it does |
| --- | --- | --- | --- |
| `schedule` | schedule slug | all schedules | Show only the workshops in this schedule, for example `2026-convention`. |
| `category` | category slug | all categories | Show only one category, for example `main-meeting`. Visitors can still change it with the Category dropdown. |
| `room` | room name | all rooms | Show only one room, for example `Aspen 1`. Visitors can still change it with the Room dropdown. |
| `show_categories` | `1` / `0` | `1` | Show the category name under each title. |
| `show_description` | `1` / `0` | `1` | Show each workshop's description. |
| `order` | `ASC` / `DESC` | `ASC` | Earliest first (`ASC`) or latest first (`DESC`). |

### Layout and formatting

| Attribute | Values | Default | What it does |
| --- | --- | --- | --- |
| `layout` | `table` / `cards` / `grid` | Setting | Which layout to use. |
| `group_by` | `date` / `category` | Setting | Group workshops by day or by category. Table and cards only. |
| `heading` | text | Setting | Heading text above the schedule. |
| `show_heading` | `1` / `0` | Setting | Show or hide the heading. |
| `time_format` | `12` / `24` | Setting | 2:30 PM or 14:30. |
| `show_day_of_week` | `1` / `0` | Setting | Add the weekday to date headings. |
| `day_extension` | minutes (`120`) or time (`02:00`) | Setting | After-midnight grace period: workshops that start after midnight but before this time are listed at the end of the previous day. `0` turns it off. |

### Visitor controls

| Attribute | Values | Default | What it does |
| --- | --- | --- | --- |
| `show_controls` | `1` / `0` | Setting | Show the row of dropdowns and the search box. `0` hides them all. |
| `show_schedule_filter` | `1` / `0` | `0` | Add a Schedule dropdown so visitors can switch schedules. |
| `show_view_switcher` | `1` / `0` | Setting | Add a View dropdown (Table / Cards / Grid). Needs `show_controls="1"`. |
| `show_search` | `1` / `0` | Setting | Add a search box that filters by title. |
| `show_reset` | `1` / `0` | Setting | Add a Reset Filters link. |

### Current day and time

| Attribute | Values | Default | What it does |
| --- | --- | --- | --- |
| `scroll_current` | `1` / `0` | Setting | Scroll to the current day and time when the page loads. |
| `past_grace` | minutes, `0`–`1440` | Setting (30) | How long after a workshop ends before it is shown as past. |

### Older attributes

Shortcodes from before version 1.9.0 still work:

- `event="slug"` behaves like `schedule="slug"`.
- `show_event_filter="1"` shows the Schedule dropdown.

New pages should use `schedule` and `show_schedule_filter`.

## Links to a filtered view

When visitors use the dropdowns, their choices are added to the page address, so you can link straight to a filtered view. For example:

```
/schedule/?csched_cat=meal&csched_view=cards
```

| Parameter | Sets |
| --- | --- |
| `csched_schedule` | Schedule slug |
| `csched_cat` | Category slug |
| `csched_room` | Room name |
| `csched_group` | `date` or `category` |
| `csched_view` | `table`, `cards` or `grid` (needs the view switcher) |
| `csched_q` | Title search text |

These only apply while `show_controls` is on.

## Styling

Theme developers can adjust the controls with these CSS variables, or add CSS under **Workshops → Settings → Custom CSS**:

- `--csched-dd-width-cat`, `--csched-dd-width-group`, `--csched-dd-width-room`: dropdown widths
- `--csched-gap`: space between controls
- `--csched-control-height`, `--csched-control-radius`: control height and corner radius
