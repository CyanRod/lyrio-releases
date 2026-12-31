# Privacy

Last changed: 31 December 2026. This policy applies to **Lyrio 2.0.0** for
Windows 11 distributed from `CyanRod/lyrio-releases`.

**In short:** Lyrio has no advertising, no telemetry and no tracking. What you
keep in the island stays in your local `data\` folder on your PC unless you
explicitly enable or trigger an online feature below.

## What Lyrio keeps on your PC

| Data | Purpose | Retention / protection |
|---|---|---|
| Clipboard history | Paste, pin and search recent copies | At most 200 items by default, until you delete them; copies from password managers are encrypted or excluded |
| Windows notifications | Display them briefly in the island | Display only; never saved to disk |
| Screen time | App names and active minutes | At most 14 days, local only |
| Wi-Fi networks nearby | Show and join networks when you open System | Not saved; Windows requires location permission to list Wi-Fi |
| Now playing media | Music tab, closed notch and Song Moments | Live playback status is not saved; Song Moments are saved only when you bookmark one |
| Notes, Song Moments & reminders | Show your notes, bookmarked moments (with optional cover snapshot) and reminders | Kept locally in `data\` until you delete them |
| Calendar feed URLs | Fetch events from calendars you add | URLs are encrypted with Windows DPAPI for your Windows account; events are not persisted |
| File shelf entries | Carry files between folders | Only file paths are stored, not copies of the files |
| Screenshots & wallpapers | Capture and display | Kept until you delete them |
| Search history | Offer recently opened items | Last 10 entries |
| Friends identity secret | Authenticate your private circles with the relay | Encrypted with Windows DPAPI for your Windows account; never printed or logged |
| KAJO API keys | Connect to an optional voice or AI provider you configure | Encrypted with Windows DPAPI for your Windows account |

## Optional online services

Lyrio only contacts external services when the corresponding feature is enabled
or triggered by you:

| Service | When it is contacted | What is sent |
|---|---|---|
| [GitHub Releases](https://github.com/CyanRod/lyrio-releases) | Every 10 minutes while **Look for updates** is on, or when you check manually | Request for `update.json` (and setup download only if you install an update) |
| [LRCLIB](https://lrclib.net) | While music plays with **Synced lyrics** enabled | Song title and artist (and album/duration for matching) |
| [Open-Meteo](https://open-meteo.com) | When you open Weather with a saved location | The city/coordinates you entered |
| [Wallhaven](https://wallhaven.cc), [Picsum](https://picsum.photos), [Bing](https://www.bing.com) | In Wallpapers, or once a day with Daily Wallpaper enabled | Requested category/section |
| Calendar providers (Google Calendar, Outlook, Todoist) | Every 30 minutes after you add a feed URL in Settings | Request to the calendar URL you supplied |
| Friends private-circle relay (`notchclock-friends.vercel.app`) | Only after you create or join a private circle | Display name, optional current song & time zone, messages, 3D gesture events and song dedications |
| Sparks (`supabase.co`) | Only when you share or view Sparks photo memories inside a Friends circle | Uploaded memory image/caption, reactions and replies |
| KAJO voice / AI (optional) | Only when configured and explicitly triggered by you | Depending on your selected engine: Xiaozhi (`api.tenclass.net` / `xiaozhi.me`), Google Gemini, OpenAI-compatible API, DeepSeek, or local Ollama (`127.0.0.1:11434`). Microphone audio (WASAPI) and optional screen/UI Automation context (DeskDive) are only captured when KAJO is actively triggered and the matching switches are enabled |

As with any online service, those providers receive your IP address and apply
their own privacy policies. Lyrio does not sell or share your data with ad
networks or brokers.

## Your controls

- Turn off any optional online feature or tab in **Settings** (including
  **Look for updates**, **Synced lyrics**, **Friends** sharing/Sparks, and
  **KAJO** screen access / safety switches).
- Delete individual entries inside each tab or remove the app's `data\` folder.
- Uninstalling `Lyrio-Setup.exe` asks whether to remove your local data.

## Questions

Open an issue at [CyanRod/lyrio-releases/issues](https://github.com/CyanRod/lyrio-releases/issues).
Do not include API keys, invite codes, tokens or personal files in public issues.
