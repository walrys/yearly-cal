# Year in color

**A Better Yearly View**

Your whole year of Google Calendar on one page: one row per month, one column per day, with every event in its own Google Calendar color.

It's inspired by [Yearbird](https://yearbird.com) and adds event colors. It isn't affiliated with Yearbird or Google.

## What it does

- Shows all your calendars, including shared ones, each with its own on/off switch and color
- Draws multi-day events as continuous bars and timed events as small markers
- Highlights a single event color when you click it
- Opens an event's date, time, location and Google Calendar link when you click it
- Steps between years, and supports light and dark mode

It only reads your calendars. It never changes them.

## What you need

A [Claude](https://claude.ai) account that can create artifacts and use connectors. The page reads your calendar through Claude's Google Calendar connector, so **opening `index.html` directly or hosting it elsewhere (such as GitHub Pages) shows an empty year**.

## Set it up

1. In Claude, go to **Settings → Connectors** and connect **Google Calendar**. Keep the connector's name as "Google Calendar", because the page looks for it by that name.
2. Download [`index.html`](index.html) and attach it to a Claude chat or Claude Code session that can create artifacts.
3. Send this message:

   > Publish the attached index.html as an artifact without changing it. Declare the `mcp` capability for the server "Google Calendar" with the tools `list_calendars` and `list_events`.

4. Open the artifact and press **Allow** when it asks to read Google Calendar.

Each person needs their own copy. Sharing your artifact doesn't share your events: the page reads the calendars of whoever is viewing it, and it may not load for people outside your Claude organization.

## Good to know

- **Calendar colors:** the connector shares each event's own color, but not a calendar's overall color. Click a calendar's colored square to match it to Google. Your choice is saved in that browser.
- **Missing calendar:** press **Add calendar** and paste its calendar ID, found in Google Calendar under **Settings and sharing → Integrate calendar**. You need access to that calendar.
- **Privacy:** events are loaded each time you open the page and aren't stored in it. Your browser saves only your settings: calendar IDs, colors and switches.

## Changing it

Everything is in `index.html`, in plain HTML, CSS and JavaScript with no build step.
