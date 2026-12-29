# Factrack

Trivia for the movies and shows you own, as a subtitle track for Plex, Jellyfin or Emby.

## Deployment

Copy `.env.example` to `.env` (or enter its values in Arcane), set the paths and deploy `compose.yaml`. Open `http://HOST:APP_PORT` (default `8642`) and follow the setup.

Set `MEDIA_PATH` to the folder Plex, Jellyfin or Emby plays from. Factrack writes a small subtitle file next to each video, so `PUID` and `PGID` need write access to it. Your videos are not changed.

Set a password during setup. Until you do, anyone on your network can change the settings, and the pages open only at a home-network address.

## Match the folders

Factrack sees `MEDIA_PATH` as `/media`. If your media server sees the same folder under another name, such as `/data`, match the two names on the setup's **Pick libraries** step.

## Upstream documentation

- [Install](https://github.com/cmgfender/factrack-server/blob/main/docs/INSTALL.md)
- [First movie](https://github.com/cmgfender/factrack-server/blob/main/docs/FIRST-RUN.md)
