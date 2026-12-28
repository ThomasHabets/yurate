# Yurate

Curate Youtube videos so that you don't miss any subscribed content.

https://github.com/ThomasHabets/yurate

## Why

I want to make a decision on every video for creators I subscribe to. And
sometimes it's hard to keep track of what I've already added to "watch later".

My workflow before this project was:

1. Go to https://www.youtube.com/feed/subscriptions
2. Go top to bottom, adding to "watch later"
3. Stop when I seem to remember having already processed these.

The new workflow is much better:

1. Load this web app.
2. Say yes or no to all videos from subscriptions.
3. The list is now empty. Next time I will only see listed videos that have been
   added.

## Setup

You'll need to create a new "Watch Later" playlist, because the regular "Watch Later"
is not available via the Youtube API, for privacy reasons.

If you use the version at <https://cement.retrofitta.se/tmp/yt/yt.html>, that should
be it.

To host on your own server, you'll need an API key. Create a file `yt-creds.js` next to the other files containing:

```
var client_id = "xxxxxx.apps.googleusercontent.com";
var api_key = "yyyyyyyy";
```

## How to use

Figure it out :-)

The worst you could do is accidentally add or remove videos to YT playlists you
did not intend to.

## Account access and storage

There is no server side. State is stored inside *your* Google Drive, and the app
only has access to its own data, not your whole Google Drive.
