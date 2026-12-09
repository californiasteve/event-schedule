# Convention Schedule

A WordPress plugin for managing and displaying a convention or event workshop schedule. It handles dates, times, rooms and categories, and offers table, card and grid layouts.

![Card layout on the front end](docs/screenshots/front-cards.png)

- **Schedules**: one for each convention or workshop schedule.
- **Workshops**: the individual sessions.
- **Categories**: classify workshops and color their bars.

## Documentation

- **[Setup guide](docs/setup.md)**: install the plugin, create schedules and categories, add workshops, configure settings and import from CSV.
- **[Shortcode reference](docs/shortcodes.md)**: every `[convention_schedule]` attribute, with examples and screenshots of each layout.

The same guide is in the WordPress admin under **Workshops → Setup & Shortcodes**.

## Quick start

1. Download the plugin zip, then in WordPress go to **Plugins → Add New → Upload Plugin**, upload it and click **Activate**. If an older version is installed, choose **Replace current with uploaded**.
2. Go to **Workshops → Schedules** and add a schedule, for example *Spring Convention 2026* (slug `spring-convention-2026`).
3. Go to **Workshops → Add New Workshop**, fill in the date, times and room, pick the schedule and a category, and publish.
4. Add a **Shortcode** block to a page with:

   ```
   [convention_schedule schedule="spring-convention-2026"]
   ```

## Layouts

| Table | Cards | Grid |
| --- | --- | --- |
| ![Table layout](docs/screenshots/front-table.png) | ![Card layout](docs/screenshots/front-cards.png) | ![Grid layout](docs/screenshots/front-grid.png) |

Choose one with `layout="table"`, `layout="cards"` or `layout="grid"`, or set the default under **Workshops → Settings**. Visitors can switch views with the **View** dropdown.

See [CHANGELOG.md](CHANGELOG.md) for version history.
