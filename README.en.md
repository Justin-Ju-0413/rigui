# Rigui · 日规

<a name="日规-rigui"></a>

[简体中文](README.md)

Ask Rigui to schedule a meeting for tomorrow, check the date and time it proposes, then save it to your calendar. You can also enter events manually, spot overlaps, and fit weekly goals into open time slots. Start with a fictional event to see where it goes.

<a name="快速开始"></a>

## Getting started

You’ll need Git, Node.js 22.22.2 or a later 22.x release, and npm. Manual scheduling requires no account or model API key. The app’s interface is in Chinese.

```sh
git clone https://github.com/Justin-Ju-0413/rigui.git
cd rigui
npm ci
npm run build
npm run preview -- --host 127.0.0.1
```

1. Open the local URL printed by Vite. The app opens on **对话** (Chat). Choose **日程** (Calendar), then select today’s date on the month grid.
2. Select **+** (**新建**, New) at the top right of the day view. Enter **Review weekly notes**, check the date and start/end times, then choose **保存** (Save).
3. Open **列表** (List) and look under **今天** (Today) for **Review weekly notes**. Refresh the page and the event will still be there. This workflow runs locally in the browser. [Manual creation browser test](e2e/views.spec.ts)

<a name="screenshots--演示"></a>

![Rigui’s mobile month grid above the Calendar, Goals, List, and Settings navigation](docs/screenshots/month.png)

*An earlier version of the month view. Selecting a date opens the day view. The current navigation also includes Chat.* [List screenshot](docs/screenshots/list.png)

## Create an event in chat

Open **设置** (Settings), enter the base URL, API key, and model name for an OpenAI-compatible endpoint, save, and return to **对话** (Chat). The browser needs an endpoint that allows cross-origin requests. A compatible model running on your machine is also an option.

Try **明天下午三点到四点整理本周笔记** (“Review weekly notes tomorrow from 3 to 4 pm”). If the model proposes a create action, the preview card shows the title and times. Check which date “tomorrow” resolved to, edit the fields if needed, and select **确认创建** (Confirm creation). Canceling the card leaves the chat intact without adding the event. With no model configured, chat directs you to Settings and manual scheduling remains available. [Chat implementation](src/ai/chat.ts) · [Mocked creation test](e2e/chat.spec.ts)

## Plan and review your week

| Task | Where to go |
| --- | --- |
| Check your schedule and conflicts | Use the month, week, day, or list view to find an event. Edit its time, recurrence, and reminder in the day view. The form flags overlapping events. |
| Reserve time for a goal | In **目标** (Goals), specify tasks, weekly frequency, and duration. Choose **排期一周** (Schedule a week), review the proposed slots, and confirm to add them to the calendar. [Planner](src/planner/schedule.ts) |
| Review the week | **本周简报** (Weekly report) in the month view calculates completion and time allocation from local records. Choose **AI 分析** for a summary from your configured model. [Weekly report](src/ai/weeklyReport.ts) |
| Back up or transfer events | In Settings, export event JSON to import into another Rigui profile. Export the current month or all events to ICS for another calendar. The JSON backup covers events. Goals, settings, and conversations are stored separately on the device. [Import and export](src/pages/SettingsView.tsx) |

<a name="limitations--限制"></a>

## Data and reminders

Events, goals, chat history, and saved model settings (including the API key) live in IndexedDB for the current browser or Electron profile. When you send a chat message, the browser makes an authenticated request to the selected provider’s `/chat/completions` endpoint. The model receives the input, current time and time zone, and up to 20 recent context messages. Titles, times, locations, and goal details retrieved during a query may appear in subsequent messages. AI weekly reports send statistics to the provider. On desktop, the Electron main process makes the request. [Request handling](src/llm/client.ts) · [Model settings](src/hooks/useLLMSettings.ts) · [Security](SECURITY.md)

Browser reminders require notification permission and an open page. The scheduler checks about every 30 seconds. Weekly report notifications are configurable in Settings. Desktop notifications work while the app is minimized and stop when you quit. A service worker can handle clicks on notifications already shown after the page closes. [Reminder scheduler](src/notify/foreground.ts)

<a name="桌面应用electron"></a>

## Electron desktop app

`npm run dev:app` starts Vite and an Electron window. `npm run build:app` packages the current platform under `release/`. The repository configures macOS DMG, Windows NSIS, and Linux AppImage targets, with `npx electron-builder --win` and `--linux` available. Desktop ICS and JSON exports use the system file dialog. Local macOS builds are unsigned by default. Public macOS distribution requires signing and notarization. [Packaging configuration](package.json) · [Published releases](https://github.com/Justin-Ju-0413/rigui/releases)

<a name="技术栈"></a>
<a name="开发"></a>
<a name="verification--验证"></a>

## Development and verification

The browser app uses React, TypeScript, Vite, Tailwind CSS, Dexie, and a PWA service worker. Use `npm run dev` for hot reload. If a newly saved event is missing on your first visit to List in development mode, repeat the save-and-refresh check using the production preview above. Run the following checks from the project directory.

```sh
npm run lint
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

The end-to-end tests use mocked model replies to check the preview, confirmation, and saved event. They also exercise missing configuration and failed requests. Evaluating a real model’s interpretation of dates requires a separate test. Run `npm run perf` for frame rate and long tasks when changing layout or animations. GitHub CI runs dependency installation, lint, unit tests, and a production build on Ubuntu. [End-to-end tests](e2e) · [CI workflow](.github/workflows/ci.yml)

<a name="current-status--当前状态"></a>
<a name="roadmap--路线图"></a>
<a name="license"></a>

## Maintenance and license

Current priorities are date parsing, scheduling correctness, notifications, backup recovery, and cross-platform releases. See the changelog for versioned changes and the usage guide for more detailed workflows. [Changelog](CHANGELOG.md) · [Usage guide](docs/usage.md) · [MIT license](LICENSE)
