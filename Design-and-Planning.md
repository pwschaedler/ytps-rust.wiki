This page is where I'll be dropping my thoughts and ideas for what and how to implement features.

Design and features will likely be very inspired by the [previous version](https://github.com/pwschaedler/yt-watch-later-search) of this tool that I was working on in Go.

# Features

* Allow a YouTube user to log in and fetch videos in a playlist.
* Search within the playlist by video name, channel, or description.
* Tag videos by topic and channel to find similar videos.
* Sort videos by date added, date published, and video length.
* (Maybe eventually) View videos in a web interface.
* (Maybe eventually) Download videos using yt-dlp for offline viewing.

# CLI

The CLI will offer the following functionality.

* Separate login functionality?
* Get YouTube videos from playlist
  * Filter videos
  * Sort videos

## Example Usage

```sh
# Login using credentials
ytps login <client-secret.json>

# List playlists associated with the logged in account
ytps playlists

# Refresh cached list of videos
ytps refresh <playlist>

# Search for videos with "programming" in the title, sort by title
# If no playlist is provided, use the last provided playlist
ytps list [playlist] --sort title --title "programming"

# Search for videos that mention "nature" in title, description, etc., sort by video length, descending
ytps list [playlist] --query "nature" --sort length --descending
```

# Modules

* YouTube login
* Reading playlist data from YouTube API
* List videos in playlist, with filtering and sorting