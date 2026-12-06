YouTube Music in your terminal: Home feed, search, library, albums, artists, radio, likes and lyrics, using ~50 MB of RAM. Data comes from YouTube Music's internal API and audio is played by mpv.

## Downloads

| File | Platform |
|------|----------|
| `termtube-x86_64.AppImage` | Linux x86_64 (includes mpv, yt-dlp and deno) |
| `termtube-aarch64.AppImage` | Linux ARM64 (includes mpv, yt-dlp and deno) |
| `termtube-macos-universal.dmg` | macOS 12+ on Apple Silicon and Intel (Homebrew recommended, see below) |

## Linux

```bash
chmod +x termtube-x86_64.AppImage
./termtube-x86_64.AppImage login     # sign in to music.youtube.com in your browser first
./termtube-x86_64.AppImage
```

If FUSE is not available, run it with `--appimage-extract-and-run`. Use `login --browser firefox` (or `chrome`, `chromium`, `brave`…) to choose the browser to read the session from.

## macOS

Recommended, with Homebrew (installs mpv and yt-dlp too, and macOS does not block it):

```bash
brew install javierlongoriaroche/tap/termtube
termtube
```

Or the app: run `brew install mpv yt-dlp`, open the `.dmg` and drag **TermTube** to Applications. It is not notarized by Apple, so the first time macOS says it "could not verify" TermTube: open **System Settings → Privacy & Security** and click **Open Anyway** (on macOS 15 and later, right-click → Open no longer works), or run `xattr -dr com.apple.quarantine /Applications/TermTube.app`. The app opens a Terminal window and guides you through signing in.

Press `?` inside the app for the key bindings.
