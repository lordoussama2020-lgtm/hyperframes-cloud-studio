# HyperFrames Cloud Studio

Watch an AI agent build a video in the cloud, in your browser.

## What you need

- A GitHub account (free)
- A Claude Pro/Max account, for the Claude Code agent

## Setup — do once (about 5 minutes)

1. Create a new repo on github.com. Name it `hyperframes-cloud-studio`. Public or Private, your choice.
2. Upload all files from this folder: on the repo page → **Add file → Upload files** → drag the whole folder in (keep the `.devcontainer` folder).
3. Click **Code** (green button) → **Codespaces** → **Create codespace on main**.
4. Wait 2–3 minutes. Setup installs FFmpeg and the HyperFrames skills automatically.
5. When the terminal is ready, run:

   ```bash
   npm run dev
   ```

6. A popup says port **3002** is available → click **Open in Browser**. This is the HyperFrames Studio UI. Keep this tab open — this is where you watch.

## Start the agent

1. Open Claude Code in the codespace (terminal: `claude`, or the Claude Code extension).
2. Fill in `VIDEO_BRIEF.md`, then paste the prompt from it.
3. Watch the work in the Studio tab. When it renders, run:

   ```bash
   npm run render
   ```

   The MP4 appears in the file list. Right-click it → Download.

## Useful commands

```bash
npm run dev      # Studio preview (port 3002)
npm run check    # lint + layout + motion check, run after every change
npm run render   # render to MP4
npm run share    # share a rendered video for review
```

## Free hours

GitHub gives personal accounts 120 core-hours a month (about 60 hours on the 2-core machine). The codespace sleeps after 30 minutes idle. When the hours run out it stops — no surprise bill, no card needed.

## If the preview link does not appear

Bottom panel → **PORTS** tab → find port **3002** → click the globe icon.

## If a render fails on the browser

Copy the error, paste it to the agent, and tell it to fix it.

## Backup path (no file upload)

Create an empty repo → create a codespace → in the terminal, download the starter zip with the `curl` command from the chat message and unzip it → then run the setup by hand:

```bash
sudo apt-get update && sudo apt-get install -y ffmpeg
npx hyperframes skills update
npm run dev
```
