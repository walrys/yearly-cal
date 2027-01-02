# Year in color

**A Better Yearly View**

Your whole year of Google Calendar on one page: one row per month, one column per day, with every event in its own Google Calendar color.

**[Open the website](https://walrys.github.io/yearly-cal/)**

It's inspired by [Yearbird](https://yearbird.com) and adds event colors. It isn't affiliated with Yearbird or Google.

## What it does

- Shows all your calendars, including shared ones, each with its own on/off switch and color
- Draws multi-day events as continuous bars and timed events as small markers
- Uses your custom event labels, with their names and colors (website only)
- Highlights a single event color when you click it
- Opens an event's date, time, location and Google Calendar link when you click it
- Steps between years, and supports light and dark mode

On the website you can also add events: click a day, drag across several, or press **New event**. Drag an event to move it to another date, or click it to change its title, dates, times, color or location. Every change can be undone straight afterwards.

Changing a repeating event changes only the date you picked. View-only calendars, birthdays, events created from Gmail and other people's invitations can't be changed here.

Turn on **Weather** to see conditions, high and low temperature, and wind speed under each date, each with its own on/off option. Choose the place, and °C or °F, from the location button in the top bar. Bold values are the forecast, which covers about two weeks; gray ones are typical for the date, averaged from the last five years. Click a day's weather for its details: the hours ahead, feels-like temperature, rain, gusts, UV, sunrise and sunset. Days already past show no weather.

Viewing needs read-only access. The page asks for permission to edit events only the first time you add or change one.

## Use the website

Open it and choose **Sign in with Google**. Until you do, it shows a made-up sample year. A sign-in lasts about an hour, then the page asks you to sign in again.

While the site hasn't been verified by Google, Google may show a warning or let in only people the owner has added as testers. If you can't get in, host your own copy.

## Host your own

It's free and has no server or build step.

1. Fork this repository. In the fork, go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`. Your site will be at `https://YOUR-NAME.github.io/yearly-cal/`.
2. In [Google Cloud](https://console.cloud.google.com/), create a project and turn on the [Google Calendar API](https://console.cloud.google.com/apis/library/calendar-json.googleapis.com).
3. Set up the [Google Auth Platform](https://console.cloud.google.com/auth/overview) with the **External** audience. Under **Audience**, add yourself and anyone else who'll use it as test users. Under **Data Access**, add the scopes `https://www.googleapis.com/auth/calendar.readonly` and `https://www.googleapis.com/auth/calendar.events`.
4. Under **Clients**, create a **Web application** client. Add `https://YOUR-NAME.github.io` under **Authorized JavaScript origins**, with no path and no slash at the end.
5. Copy the client ID into `CLIENT_ID` near the top of the script in `index.html`, and commit.

The client ID is meant to be public. Never add the client *secret*; this page doesn't use it.

## Use it inside Claude instead

The same file works as a [Claude](https://claude.ai) artifact, using Claude's Google Calendar connector with no Google Cloud setup.

1. In Claude, go to **Settings → Connectors** and connect **Google Calendar**. Keep that name.
2. Attach [`index.html`](index.html) to a chat or Claude Code session that can create artifacts, and send:

   > Publish the attached index.html as an artifact without changing it. Declare the `mcp` capability for the server "Google Calendar" with the tools `list_calendars` and `list_events`.

3. Open the artifact and press **Allow**. This version is view-only and has no weather.

The connector doesn't pass on custom event labels, so those events may show a different color. It doesn't share calendars' overall colors either, so click each calendar's colored square once to match it to Google.

## Good to know

- **Missing calendar:** press **Add calendar** and paste its calendar ID, found in Google Calendar under **Settings and sharing → Integrate calendar**. You need access to that calendar.
- **Weather data** comes from [Open-Meteo](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Its free service is for non-commercial use, so a commercial copy of this site needs a paid plan.
- **Privacy:** events go straight between Google and your browser and aren't stored by this site. Weather, if you turn it on, sends your chosen place to Open-Meteo. See the [privacy page](https://walrys.github.io/yearly-cal/privacy.html).
