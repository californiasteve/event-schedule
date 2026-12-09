# Setup guide

This guide walks through installing Convention Schedule and getting a schedule onto a page. The same steps are in the WordPress admin under **Workshops → Setup & Shortcodes**.

![Setup & Shortcodes admin page](screenshots/admin-setup-page.png)

## 1. Install the plugin

1. Download the plugin zip for the release you want.
2. In WordPress, go to **Plugins → Add New → Upload Plugin**, choose the zip and click **Install Now**.
3. Click **Activate**.

To upgrade, upload the new zip the same way and choose **Replace current with uploaded**. Your workshops, schedules and settings are kept.

Once active, a **Workshops** menu appears in the admin sidebar with these pages:

| Menu item | What it's for |
| --- | --- |
| Workshops | List of all workshops, with date, time and room columns. |
| Add New Workshop | Create a workshop. |
| Schedules | One per convention or workshop schedule. |
| Schedule Categories | Workshop types, such as Main Meeting, Workshop or Meal. Categories drive the filter dropdown and color bars. |
| Settings | Display defaults, category colors, saved rooms, custom CSS and CSV import/export. |
| Setup & Shortcodes | The built-in version of this guide. |

## 2. Create schedules

Go to **Workshops → Schedules** and add one schedule for each convention, conference, retreat or track. Give each a clear slug, because the shortcode uses it:

| Schedule | Slug |
| --- | --- |
| 2026 Convention | `2026-convention` |
| 2027 Convention | `2027-convention` |
| Service Workshops | `service-workshops` |

Each workshop belongs to one schedule, and each schedule can have its own page.

> Schedule Events were merged into Schedules in version 1.9.0. Existing event assignments moved to a schedule with the same slug, so older `event=""` shortcodes still show the same workshops.

## 3. Create categories

Go to **Workshops → Schedule Categories** and add categories such as *Main Meeting*, *Workshop*, *Meal*, *Entertainment* and *Service*. You'll pick a color for each one in Settings.

## 4. Configure settings

Go to **Workshops → Settings**.

![Display Defaults settings](screenshots/admin-settings-display.png)

**Display Defaults** apply to every schedule on the site unless a shortcode overrides them:

- **Default Layout**: Table, Cards or Grid.
- **Heading**: show a heading above the schedule, and its text.
- **Time Format**: 12-hour (2:30 PM) or 24-hour (14:30).
- **Day of Week**: show "Friday, April 17, 2026" instead of "April 17, 2026".
- **After-Midnight Grace Period**: extend each day past midnight (for example until 2:00 AM), so a late-night dance stays under the evening it belongs to. Off by default. See [After-midnight workshops](#after-midnight-workshops).
- **Top Controls**: show the Category / Group By / Room dropdowns, the View switcher, the Reset Filters button and the title search box. Drag the items under **Control Order** to reorder them.
- **Default Group By**: group by date or by category.
- **Dropdown Widths**: width of each control, as a percentage.

![Category colors and saved rooms](screenshots/admin-settings-colors-rooms.png)

- **Category Color Bars**: choose a color for each category. It appears as a bar on table rows, cards and grid items. **Table Category Bar Width** sets how wide the bar is in the table layout.
- **Saved Rooms**: one room per line. These fill the Room dropdown when you edit a workshop. Numbered rooms such as *Aspen 1* and *Aspen 2* stay separate, and a combined label such as *Aspen* or *Aspen 1 & 2* covers both in the grid and the room filter.
- **Current Day / Time Behavior**: scroll to the current day and time when the page loads, and how many minutes after a workshop ends before it is shown as past.
- **Custom CSS**: extra CSS printed after the plugin's own styles. You can export and import it as a `.css` file.

Click **Save Settings** when you're done.

## 5. Add workshops

Go to **Workshops → Add New Workshop**.

![Edit Workshop screen](screenshots/admin-edit-workshop.png)

1. Enter the title and, optionally, a description in the editor.
2. Under **Workshop Details**, set the **Date**, **Start Time** and **End Time**.
3. Pick a **Room** from your saved rooms, or type a different one.
4. Choose the **Schedule** it belongs to.
5. Tick one or more **Schedule Categories** in the sidebar.
6. Click **Publish**.

Only published (or scheduled) workshops appear on the front end.

![Workshops list](screenshots/admin-workshops.png)

## 6. Put a schedule on a page

1. Create a page, for example *Schedule*.
2. Add a **Shortcode** block (in Elementor, a **Shortcode** widget).
3. Enter the shortcode with your schedule's slug:

   ```
   [convention_schedule schedule="2026-convention"]
   ```

4. Publish the page.

Use straight quotes (`"`) in shortcodes, not curly quotes. See the [shortcode reference](shortcodes.md) for all options.

## After-midnight workshops

Conventions often have events that run past midnight. To keep them with the evening they belong to:

- Set **Workshops → Settings → After-Midnight Grace Period**, for example *Extend each day until 2:00 AM*. A workshop that starts at 12:30 AM Saturday is then listed at the end of Friday, and its time still reads 12:30 AM.
- For a single workshop that starts later than the grace period, edit it and tick **Display this workshop on the previous schedule day**.
- One page can use its own grace period with `day_extension`, for example `[convention_schedule day_extension="02:00"]`. Use `day_extension="0"` to turn it off for that page.

## Import and export workshops (CSV)

The CSV tools are at the bottom of **Workshops → Settings**.

![CSV import and export](screenshots/admin-settings-csv.png)

- **Export Workshops CSV** downloads every workshop with these columns: `id`, `title`, `description`, `date`, `start`, `end`, `room`, `categories` (slugs separated by `|`), `schedule` (slug) and `previous_day` (1 or 0).
- **Import Workshops CSV** creates new workshops. A row with an existing `id` updates that workshop, and fields you don't import are left as they are. Schedules and categories that don't exist yet are created.

Files from spreadsheets or registration systems work too. If the column names don't match, a **Match CSV Columns** screen shows each column with sample values so you can choose where it goes, such as *Session Name → Title* or *Location → Room*. A single column like "9:00 AM - 10:30 AM" can be split into start and end times. If no column is a schedule, choose an existing schedule or create a new one for the whole file. Tick **Let me review how columns are matched before importing** to see this screen for any file.

![Match CSV Columns screen](screenshots/admin-csv-match.png)

## Troubleshooting

- **The shortcode shows as plain text**: use a Shortcode block or widget, and check that the plugin is active.
- **No workshops display**: check that they are published and assigned to the schedule or category the shortcode filters on.
- **The wrong workshops show**: check that the schedule slug in the shortcode exactly matches the one under **Workshops → Schedules**.
- **Changes don't appear**: clear your WordPress, Elementor, server and CDN caches.
