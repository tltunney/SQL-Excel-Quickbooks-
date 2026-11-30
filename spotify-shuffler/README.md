# Playlist Shuffler

A one-page web app that logs into Spotify and **permanently shuffles a playlist's custom order**. It's built for playlists you added album by album.

- **Spread out albums** (on by default): songs from the same album won't play back to back.
- **Preview + re-roll**: you see the new order before anything changes.
- **Two modes:**
  - **Fast** rewrites the playlist in batches of 100. It finishes in seconds, but every song's "Date added" resets.
  - **Keep "Date added"** moves songs one at a time. It's slower but keeps dates and local files.
- **Undo**: the original order is saved in your browser before each shuffle, and **Restore previous order** puts it back.

Everything runs in your browser. There's no server, and your login token stays in your browser's localStorage.

## Setup (one time, ~5 minutes)

1. Go to <https://developer.spotify.com/dashboard>, log in, and click **Create app**.
   - Name/description: anything.
   - **Redirect URI:** `http://127.0.0.1:8888/` (exactly like that, trailing slash included).
     Spotify doesn't accept `localhost` anymore, so you have to use `127.0.0.1`.
   - Tick **Web API**, agree to the terms, and save.
2. Open the app's **Settings** and copy the **Client ID**.
3. Under **User Management**, add your own Spotify account's email if you'll log in with a different account.

> Spotify's Feb 2026 rules: Development Mode apps need the app owner to have **Spotify Premium**, and they're limited to 5 users.

## Run it

From this folder:

```bash
# macOS / Linux
python3 -m http.server 8888 --bind 127.0.0.1

# Windows
py -m http.server 8888 --bind 127.0.0.1
```

Then open **http://127.0.0.1:8888/**, paste your Client ID, and log in. Pick a playlist, check the preview, and hit **Shuffle this playlist**.

In the Spotify app, sort the playlist by **Custom order** to see the result. You may need to pull down to refresh on mobile.

## Notes

- Only playlists you own or collaborate on are listed, because Spotify won't let anyone else reorder a playlist.
- Fast mode is turned off automatically if the playlist has local files or unavailable songs, because the API can't re-add those.
- If the playlist changed after you opened it (you added a song somewhere else), the app reloads it instead of overwriting anything.
