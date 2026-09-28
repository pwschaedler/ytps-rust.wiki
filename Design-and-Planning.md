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

# Modules

* YouTube login
* Reading playlist data from YouTube API
* Filtering and sorting results