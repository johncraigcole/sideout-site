---
layout: help
title: "Live Streaming"
---

# Live Streaming

SideoutCam can stream the game live, with the scoreboard and sponsors, to **YouTube**, **Facebook**, or any **RTMP / RTMPS** service (Twitch, Restream, ...). Streaming is separate from recording: you can stream, record, or both.

The stream goes out over whatever internet connection the camera phone has, like any other app:

- **Joined to a Wi-Fi network** (the school's Wi-Fi, or a **Personal Hotspot** from another phone): the stream uses that Wi-Fi.
- **Not joined to any network:** the stream uses the camera phone's **cellular** connection. Keep Wi-Fi switched on anyway: the two phones need it to talk to each other, even without joining a network.
- **Joined to a Wi-Fi network that asks you to sign in** (a sign-in or "accept terms" page) or has no internet: the stream may fail to start or keep dropping. Sign in first in Safari, or forget that network and use cellular or a hotspot.

You need a good connection: about 3.5 Mbps upload for 720p, or 6 Mbps for 1080p. The quality adjusts automatically on a weak connection. Choose the quality in Home ▸ **Live Streaming ▸ Quality**. Streaming makes the phone work hard: over a long game, a Wi-Fi network or another phone's Personal Hotspot keeps the camera phone cooler than its own cellular ([Keeping the Camera Phone Cool](12-Keeping-the-Phone-Cool.md)).

## Setting up

Home ▸ **Live Streaming** shows each team's setup (use **Team** at the top to switch between your teams).

### YouTube

1. **Turn on live streaming for the channel, at least a day before the game.** This step is easy to miss. In **YouTube Studio** (studio.youtube.com, signed in as the channel), click **Create ▸ Go live**.
   - The first time, YouTube starts a **24-hour wait** at this point. The wait only begins once you do this. Turning on live streaming in the channel's settings or verifying the account isn't enough.
   - Until the 24 hours are up, Go Live in SideoutCam fails with "(liveStreamingNotEnabled, HTTP 403)". A stream key from that channel won't work either.
   - Once the wait is over, Studio opens its live control room. You can close it: SideoutCam doesn't need it.
   - Do this for **each channel** you stream to. A channel that has streamed before is already set up.
2. In **Accounts**, sign in to YouTube with the account that manages the channel. If your Google account has several channels, pick this one when Google asks you to **choose an account or brand account**. The sign-in belongs to that one channel. For a second channel, use **Add Another** and pick that channel.
3. In **My Teams ▸ the team ▸ YouTube**, choose that YouTube account for the team.

That's all. When you go live, Sideout creates the broadcast for you (Sports category, titled like "20261004 Westview vs. Eastside") and gives you a link to share. No stream key needed.

### Who can watch (visibility)

Each team has a **Live stream visibility** (My Teams ▸ the team ▸ **YouTube**):

- **Unlisted** (the default): anyone with the link can watch. It isn't in search or on your channel page.
- **Public**: anyone can watch, and it shows on your channel and in YouTube search. Subscribers may be notified, and it stays on the channel afterwards. Think about players' privacy before choosing this.
- **Private**: only people you invite in YouTube Studio. Viewers need a Google account and an invitation, so it rarely suits a game.

The Go Live button shows the visibility, e.g. **Go Live · YouTube · Unlisted**. Tap it to go live with the team's visibility, or **hold** it to pick another for this stream. While live, **Visibility** under the stream (on either phone) changes it, and viewers keep the same link. Making it Public asks first. After the stream ends, change it in YouTube Studio.

YouTube can keep a stream private for apps it hasn't approved yet; if it does, Sideout tells you.

### How far behind viewers are (stream delay)

YouTube viewers always watch a little behind the game, because YouTube stores some video on their device so short hiccups don't interrupt it. Each team has a **Stream delay** (My Teams ▸ the team ▸ **YouTube**):

- **Normal** (the default): about 15–30 seconds behind. The most video is stored, so a stall of several seconds in the gym's connection, or in a viewer's (a parent on cellular in a car), doesn't show. Best where the internet is poor.
- **Low**: about 5–10 seconds behind. Points show up sooner, but viewers see a spinner more often when a connection stalls. Good for a gym with solid internet.
- **Ultra-low**: about 2–5 seconds behind. The most buffering, and YouTube limits some features (no 1080p, no captions).

YouTube sets the delay when the stream is created, so a change applies to the next stream, not one that's already live. Facebook and Custom RTMP streams aren't affected by this setting.

An optional **YouTube backup key** (YouTube Studio ▸ Create ▸ Go live ▸ Stream) is only used if creating the broadcast fails.

### Facebook

1. In Facebook **Live Producer**, choose where to post (your profile, a Page, or a Group), pick **Streaming software**, and turn on **Persistent stream key**.
2. Copy the key. In Sideout, go to **Accounts ▸ Stream Keys ▸ Add Stream Key**, choose **Facebook**, and paste it.
3. In **My Teams ▸ the team ▸ Live Streaming** (or Home ▸ Live Streaming), pick the key for the team.

A persistent key stays the same every time, so you only set it up once.

**On game day, Facebook needs one more tap.** Going live from SideoutCam sends the video to Facebook, but Facebook keeps it as a private preview until you publish it:

1. Open **Live Producer** (facebook.com/live/producer, on a computer or in a phone's web browser), choose the same place to post (profile, Page or Group), with **Streaming software** selected.
2. Tap **Go Live** in SideoutCam (or on SideoutTally). After a few seconds, the camera's picture appears as a preview in Live Producer.
3. Click **Go Live** in Live Producer (Facebook may call it **Go Live Now**). Only now can viewers see it.

So someone needs Live Producer open at the start of the game. Facebook changes its screens from time to time, so the button may move.

- **One live video at a time per key:** a second stream on the same persistent key at the same time can be refused or dropped.
- **Keep the key private:** anyone who has it can stream to your post. If it gets out, make a new key in Live Producer and replace it in **Accounts ▸ Stream Keys**.

### Other services (Custom RTMP)

Add a **Custom RTMP** stream key with the service's **server address** (e.g. `rtmps://…/app`) and **stream key**, then pick it for the team.

## Going live

Tap **Go Live** on the camera screen. If the team has more than one destination set up, **Go Live…** lets you pick YouTube, Facebook or Custom.

In SideoutTally it works the same way: with one destination set up, **Go Live** shows which one (and, for YouTube, its visibility; hold to pick another) and goes live there. With more than one, **Go Live…** opens a list (YouTube, Facebook, Custom RTMP) with a tick on the one you used last; tap where to go live. (An older SideoutCam on the camera phone always uses the destination you last went live with.)

- **Between sets**, the stream stays up and shows a card: "Starting soon", "Waiting for Set 2 to start", or "Final". These cards are only on the stream, never in your recordings.
- **When you pause**, viewers see "Stream paused momentarily" with the game and the reason (e.g. "Westview timeout") or your message.
- **No sound while waiting:** viewers hear nothing while a card is showing (including when you pause) or while a warm-up is on, so music in the gym at those times can't get your stream blocked for copyright. "Starting soon", "Waiting for Set 2 to start" and "Stream paused momentarily" tell viewers when sound will start or return. Sound comes back when a set starts or you resume. Your recordings keep their sound, and music during play still goes out on the stream.
- **Share link** (YouTube) gives you the link to send to family and friends, on either phone.
- **End Stream** finishes the broadcast. Recording isn't affected.

## Weak signal and dropped connections

- **Weak signal:** when the connection can't keep up, the stream lowers its quality by itself, and viewers see a notice across the top: *"Weak network signal. Stream may appear choppy and could stop. Stream will remain active in case signal strength improves."* It disappears once the signal recovers. Both phones show **Weak signal** next to LIVE. Your recording is never affected.
- **When even score only is too much,** a team's [Live Score Page](14-Live-Score-Page.md) keeps working: it needs almost no signal, and the stream's cards show its link.
- **Score only:** when the signal stays too weak for video for about 20 seconds, the stream stops sending the camera picture and shows only the score: every finished set and the current set's running score, what's happening ("Set 3", "Timeout", "Waiting for Set 4 to start") and the note *"Low bandwidth: showing the score only. Video will return when the signal improves."* It needs only a fraction of the upload, so viewers can keep following the game on a connection that can't carry video. Viewers keep the same link. Every few minutes (after 2 minutes, then a little longer each time, up to 10) it tries video again, and stays on video once the signal holds for 45 seconds. Both phones show **Score only** with the time until it tries video; **Try Video Now** (on the camera screen, or tap LIVE on the remote) tries it straight away. Your recording is never affected: it keeps the full video with the scoreboard. To turn this off, Home ▸ **Live Streaming ▸ Score only on a weak signal**.
- **Connection lost:** Sideout keeps trying to reconnect every 10 seconds, and both phones show **Reconnecting — signal lost**. When it's back, the stream starts as score only (the lightest stream is the one most likely to stay up) and tries video after 2 minutes. On YouTube the broadcast stays open, so viewers keep the **same link** and the stream picks up where it left off when the signal returns. Tap **End Stream** to stop trying.
- If SideoutCam has to restart mid-game, **Go Live** again for the same game continues the same YouTube broadcast and link.
- **YouTube's view of the stream:** while you're live on YouTube (signed in through Accounts), the Live row on both phones shows how YouTube rates the stream and how many are watching, e.g. "YouTube: Good · 23 watching", checked every 30 seconds (the same rating as Stream health in YouTube Studio, so you don't need Studio open). It turns orange or red with YouTube's reason ("YouTube says: Video bitrate is low") when YouTube rates it OK or Bad. If it says Good while a viewer sees a spinner, the stream is fine and the hold-up is on their connection: they can pick a lower quality (gear icon) or rewind a few seconds. Not shown for Facebook or stream-key streams.
- **Phone too hot:** pause the stream with a message for viewers, then resume on the same link once it cools. See [Keeping the Camera Phone Cool](12-Keeping-the-Phone-Cool.md).
- If the stream can't start at all (for example, a stream key was rejected), Sideout tells you why instead of retrying.
