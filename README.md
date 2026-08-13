# FrameForge — AI Video Generator

This folder contains the static FrameForge AI Video Generator prototype. It includes the interactive dashboard, Create Video workspace, AI Director demo state, project navigation, and a downloadable demo MP4 export.

## Publish permanently

The easiest route is Netlify Drop:

1. Open https://app.netlify.com/drop and sign in or create a free account.
2. Unzip `frameforge-studio.zip` on your computer.
3. Drag the unzipped `frameforge-studio` folder onto the Netlify Drop area.
4. Netlify will provide a permanent public URL. You can change the site name under **Site configuration**.

For Vercel, create a new project, import this folder, and deploy it as a static site. For GitHub Pages, upload the files to a repository and enable Pages from the repository's Settings.

## Local preview

Open `index.html` directly in a browser, or run:

```bash
python3 -m http.server 4173
```

Then visit `http://localhost:4173`.

## Important limitation

This is a frontend prototype. The **Download demo video** action downloads the included sample `frameforge-demo.mp4`. It is not a real AI-rendered video. Real prompt-to-video generation requires a video-generation provider and a secure backend integration.

## Files

- `index.html` — application markup and screens.
- `style.css` — responsive dark cinematic studio styling.
- `app.js` — navigation, AI Director mock state, and demo-download interaction.
- `frameforge-demo.mp4` — sample downloadable demo video.
- `README.md` — publishing and usage instructions.
