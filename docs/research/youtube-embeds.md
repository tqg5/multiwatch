# What YouTube embeds allow and require for a multi-Watch Stage

Research for [issue 3](https://github.com/tqg5/multiwatch/issues/3). Sources are YouTube and Google developer docs, YouTube Help, and YouTube terms, retrieved 23 December 2026. Each claim cites the page that owns it. Where those pages are silent, this note says so.

## Answer in brief

A public site may show YouTube videos through the official embeddable player. Several IFrame players can sit on one page. Each player can play, pause, seek, mute, and set volume through the IFrame Player API. Live Chat is not part of the video player; YouTube documents a separate Live Chat iframe that requires a matching `embed_domain` and is not available on mobile web. Official Help does not say whether that chat iframe can send messages. Embedded players must be at least 200×200 px. A page may autoplay at most one YouTube player at a time. Autoplayed embeds do not increment video views. Official sources do not document a hard cap on players or chats per page, and they do not say whether an embed counts toward concurrent live viewers.

## Terms that govern embeds

YouTube’s Terms of Service allow showing YouTube videos through the embeddable YouTube player. Viewing or listening to Content is for personal, non-commercial use. The same terms forbid inaccurate measurements of genuine engagement, public screenings, and selling ads on a page whose only content of value is YouTube videos. [YouTube Terms of Service](https://www.youtube.com/t/terms)

The YouTube API Terms of Service and Developer Policies apply to all access and use of the YouTube embedded player. [Embed videos & playlists](https://support.google.com/youtube/answer/171780?hl=en)

An API Client that uses YouTube API Services must display a link to YouTube’s Terms of Service and state in its own terms that users agree to be bound by those terms. It must also require users to agree to a privacy policy that, among other things, notifies users that the client uses YouTube API Services and links to the Google Privacy Policy. [YouTube API Services Developer Policies, III.A](https://developers.google.com/youtube/terms/developer-policies)

API Clients must not charge users to watch content in an embedded YouTube player, and must not gate playback behind any action other than clicking play. [Developer Policies, III.F.3](https://developers.google.com/youtube/terms/developer-policies)

API Clients must not sell advertising on a page that contains YouTube API Data unless other content on the same page offers enough independent value. [Developer Policies, III.G.1](https://developers.google.com/youtube/terms/developer-policies)

The product name must not use “YouTube” or variants such as “YT”. Pages that display YouTube content must attribute YouTube as the source. [Branding Guidelines](https://developers.google.com/youtube/terms/branding-guidelines)

## IFrame Player API: several players, live versus VOD, volume, mute, pause, play, seek

The IFrame Player API lets a site embed a YouTube video player and control it with JavaScript: queue videos, play, pause, stop, adjust volume, and listen for player events. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

A page that uses the API must implement `onYouTubeIframeAPIReady`. The docs say that function “might create the player objects that you want to display when the page loads,” which is the documented path for more than one player. Each `YT.Player` is constructed against its own DOM element or iframe id. The API reference does not publish a maximum player count. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

The same embed URL form, `https://www.youtube.com/embed/VIDEO_ID`, is documented for loading a video. Live versus VOD is not given a separate player constructor. [Embedded Players and Player Parameters](https://developers.google.com/youtube/player_parameters)

For a live event, `getDuration()` returns the elapsed time since the live stream began, not a VOD length. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

Playback methods documented for a player:

- `playVideo()` plays the cued or loaded video. A playback counts toward the official view count only if it is initiated via a native play button in the player. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)
- `pauseVideo()` pauses the currently playing video. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)
- `seekTo(seconds, allowSeekAhead)` seeks to a time in the video. If the player is paused, it stays paused; from other states it plays. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)
- `mute()`, `unMute()`, `isMuted()`, `setVolume(0–100)`, and `getVolume()` control volume per player. `getVolume()` still returns the volume while muted. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

The current player-parameter list does not include a `mute` parameter. Volume and mute for a Stage control belong on the IFrame API methods above, or on the player’s own controls. Keyboard `[m]` mute is documented when keyboard controls are enabled. [Embedded Players and Player Parameters](https://developers.google.com/youtube/player_parameters)

`enablejsapi=1` is required for IFrame API control. When using the API, YouTube says to always specify the host page as `origin`. [Embedded Players and Player Parameters](https://developers.google.com/youtube/player_parameters)

The browser must support HTML5 `postMessage`. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

The IFrame Player API does not require authorization, just as a person does not need to log in to YouTube to watch a video. [Developer Policies, III.D.2](https://developers.google.com/youtube/terms/developer-policies)

### Live DVR, pause, and rewind

YouTube’s DVR feature lets viewers pause, rewind, and continue during a live stream. If DVR is off, viewers cannot seek back while the stream is live. DVR may be limited or unavailable for streams longer than 12 hours. Viewers can never seek back to before the stream went live. [Turn on DVR on live streams](https://support.google.com/youtube/answer/9296823?hl=en)

The Live Streaming API documents `enableDvr`: whether viewers can access DVR controls (pausing, rewinding, or fast forwarding) while watching. Default is `true`. [liveBroadcasts resource](https://developers.google.com/youtube/data/reference/rest/v3/liveBroadcasts)

The IFrame API documents `seekTo` for “the video” and does not separately document live DVR seeking in an embed. Whether an embedded live Watch can rewind therefore depends on the broadcast’s DVR setting and on player behavior the IFrame docs do not spell out for live embeds.

### Embedding eligibility

A video’s `status.embeddable` says whether it can be embedded. Even when the uploader allows embedding, playback in an embedded player can still be blocked by platform policies or claims. [videos resource](https://developers.google.com/youtube/data/reference/rest/v3/videos)

Error `101` / `150`: the owner does not allow the video to play in embedded players. Error `100`: the video was removed or is private. Error `153`: the request lacks `HTTP Referer` or equivalent API Client identification. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

Age-restricted videos cannot be watched on most third-party websites and redirect viewers to YouTube. [Embed videos & playlists](https://support.google.com/youtube/answer/171780?hl=en)

For a live broadcast, `contentDetails.enableEmbed` says whether it can play in an embedded player. Default is `true`. Enabling embedding requires live embedding eligibility. If the video is recorded, the same setting applies to the recording. [liveBroadcasts resource](https://developers.google.com/youtube/data/reference/rest/v3/liveBroadcasts)

“Embed live streams” is listed as an Advanced feature for creators. [Learn about feature access for YouTube Creators](https://support.google.com/youtube/answer/9890437?hl=en)

## Live Chat embed

Live Chat is for live streams and Premieres. YouTube Help states: “The Live Chat feature is only available on YouTube watch pages, not on embedded players.” [Learn about live streams](https://support.google.com/youtube/answer/15270973?hl=en)

Separately, during a live stream, Live Chat can be embedded on a site with an iframe. Embedding Live Chat is not available on mobile web. The iframe URL is:

`https://www.youtube.com/live_chat?v=VIDEO_ID&embed_domain=DOMAIN`

`embed_domain` must match the URL of the page embedding the chat. If they differ, the embedded chat will not open. Example given: embedding on `www.example.com/youtube_chat` uses embedding domain `www.example.com`. [Use Live Chat during your live stream or Premiere](https://support.google.com/youtube/answer/2524549?hl=en)

Those Help pages do not document:

- whether the embedded chat requires the Viewer to be signed in to YouTube to view messages
- whether the embedded chat can send messages
- a `embed_domain` value for localhost, preview hosts, or IP addresses
- embedding Live Chat replay
- embedding VOD comments

### Login and sending on YouTube itself

On a YouTube watch page, posting to Live Chat is: join the stream, click “Say something,” enter a message, click Send. [Watch live streams](https://support.google.com/youtube/answer/9879686?hl=en)

A Google account is required for some YouTube features. Creating a YouTube channel gives access to making comments. [YouTube Terms of Service](https://www.youtube.com/t/terms)

Signed-out viewers can view comments on a TV, but cannot reply or post. [Post & interact with comments](https://support.google.com/youtube/answer/6000964?hl=en)

Channels may restrict who can send Live Chat messages (subscribers-only, members-only, commentary mode, slow mode). [Moderate live chat](https://support.google.com/youtube/answer/9826490?hl=en) [Learn about live streams](https://support.google.com/youtube/answer/15270973?hl=en)

Sending a Live Chat message through the Data API (`liveChatMessages.insert`) requires OAuth. That is a custom chat path, not the official chat embed. The product map puts a custom chat system out of scope. [liveChatMessages.insert](https://developers.google.com/youtube/v3/live/docs/liveChatMessages/insert)

The site itself must not collect YouTube login credentials. Chat login stays on YouTube. [Developer Policies, II.4 and III.D.2](https://developers.google.com/youtube/terms/developer-policies)

### VOD comments versus Live Chat

Live Chat is available while the live broadcast is active. After the broadcast ends, Live Chat is no longer available for that event. `liveStreamingDetails.activeLiveChatId` is present only for an active live broadcast with chat enabled; when the broadcast completes, that field is removed and the chat closes. [liveChatMessages resource](https://developers.google.com/youtube/data/reference/rest/v3/liveChatMessages) [videos resource](https://developers.google.com/youtube/data/reference/rest/v3/videos)

After a live stream ends, Live Chat replay is available on stream archives and replays the chat as it appeared while live. Replay is on by default. Streams edited in the video editor do not have chat replay. [Moderate live chat](https://support.google.com/youtube/answer/9826490?hl=en) [Learn about Live Chat](https://support.google.com/youtube/answer/15268877?hl=en)

Made-for-kids lives disable Live Chat, Live Chat replay, Super Chat, and comments on archives. [Avoid restrictions on YouTube live streaming](https://support.google.com/youtube/answer/2853834?hl=en)

VOD comments are a watch-page comment thread, not Live Chat. Official Help documents posting comments on YouTube, not an official comments iframe for third-party sites. [Post & interact with comments](https://support.google.com/youtube/answer/6000964?hl=en)

The official Live Chat embed instructions apply “during a live stream.” They do not document using `live_chat` for a VOD, a completed live, or chat replay. [Use Live Chat during your live stream or Premiere](https://support.google.com/youtube/answer/2524549?hl=en)

## Minimum player size, autoplay, and mobile playback

Embedded players must have a viewport of at least 200px by 200px. If the player shows controls, it must be large enough to display those controls without shrinking the viewport below that minimum. YouTube recommends 16:9 players be at least 480×270. The same size rule is in the IFrame API requirements, the player-parameter docs, and Required Minimum Functionality. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference) [Embedded Players and Player Parameters](https://developers.google.com/youtube/player_parameters) [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality)

A thumbnail that initiates playback must be at least 120×70. [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality)

`autoplay` defaults to `0`. If autoplay is enabled, playback happens without user interaction, so playback data collection and sharing occur on page load. [Embedded Players and Player Parameters](https://developers.google.com/youtube/player_parameters)

Required Minimum Functionality for automatic playback, including `autoplay` and programmatic play through the IFrame API:

- Do not start automatic playback until more than half of the player is visible.
- A page or screen must not have more than one YouTube player that automatically plays content at the same time.

[Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality)

`onAutoplayBlocked` fires when the browser blocks autoplay or scripted playback, including `autoplay`, `loadVideoById`, `loadPlaylist`, `loadVideoByUrl`, and `playVideo`. Triggers include unmuted playback without user interaction, or a missing Permissions Policy for autoplay on a cross-origin iframe. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

On iOS, `playsinline=0` (current default, subject to change) plays fullscreen; `playsinline=1` plays inline in mobile browsers. [Embedded Players and Player Parameters](https://developers.google.com/youtube/player_parameters)

360° playback has limited support on mobile devices. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

Embedded Live Chat is not available on mobile web. [Use Live Chat during your live stream or Premiere](https://support.google.com/youtube/answer/2524549?hl=en)

YouTube mobile web requires JavaScript. [Use YouTube on mobile browsers](https://support.google.com/youtube/answer/3008060?hl=en)

API Clients must not play YouTube content from a background player that is not displayed on the page, tab, or screen the user is viewing. [Developer Policies, III.I.9](https://developers.google.com/youtube/terms/developer-policies)

API Clients must not overlay or obscure any part of an embedded player, including controls. [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality)

The Developer Policies compliance guide says overlays for consent or playback controls such as mute, fullscreen, play, and pause are acceptable if they do not conflict with YouTube player UI. [Complying with YouTube's Developer Policies](https://developers.google.com/youtube/terms/developer-policies-guide)

API Clients that use the embedded player must provide identity through the `HTTP Referer` header. Missing Referer can block playback with error 153. [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality) [Embed videos & playlists](https://support.google.com/youtube/answer/171780?hl=en)

## Whether official embeds count as viewers

YouTube Help: “Embedded videos that are autoplayed don't increment video views.” The same page documents adding `&autoplay=1` to make an embed autoplay. [Embed videos & playlists](https://support.google.com/youtube/answer/171780?hl=en)

The IFrame API: a playback counts toward a video’s official view count only if it is initiated via a native play button in the player. [IFrame Player API Reference](https://developers.google.com/youtube/iframe_api_reference)

Public views are counted the moment a video starts to play, including long-form VODs and live streams. YouTube may discard low-quality playbacks. Watching the same video on several devices, or streaming it across several windows and tabs, are examples of low-quality playbacks. [How engagement metrics are counted](https://support.google.com/youtube/answer/2991785?hl=en)

The Data API `statistics.viewCount` counts views when a video begins to play, including autoplay. That field describes the public view count; it does not override the Help statement that autoplayed embeds do not increment views. [videos resource](https://developers.google.com/youtube/data/reference/rest/v3/videos)

YouTube Analytics treats “External sources” as traffic from websites and apps that have the video embedded or linked. [Understand your YouTube content performance](https://support.google.com/youtube/answer/12220281?hl=en)

If a live player is embedded on an external site with auto start, ads are turned off for that live stream. [Monetize your live stream](https://support.google.com/youtube/answer/7385599?hl=en)

Concurrent viewers are “the number of simultaneous viewers” of a live stream. [See your live stream’s metrics](https://support.google.com/youtube/answer/2853833?hl=en)

`liveStreamingDetails.concurrentViewers` is the number of viewers watching the broadcast at the time of the request, if the broadcast has active viewers and the owner has not hidden the view count. YouTube stops tracking concurrent viewers when the broadcast ends. Data API concurrent counts may differ from YouTube Analytics. [videos resource](https://developers.google.com/youtube/data/reference/rest/v3/videos)

None of the Help or Data API pages above say that a person watching through an official embed is included in, or excluded from, concurrent viewers. They also do not say that a multi-Watch page counts as one concurrent viewer per Watch.

API Clients must not replace YouTube metrics with independently calculated numbers, and must not create derived metrics from API Data. A site-side “viewers on this Stage” count is not a YouTube metric unless it is labeled as not from YouTube. [Developer Policies, III.E.4.h](https://developers.google.com/youtube/terms/developer-policies)

## Documented limits on several players or chats on one page

Documented limits that apply to a multi-Watch Stage:

- At most one YouTube player on a page or screen may automatically play at a time. [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality)
- Each embedded player still needs a 200×200 viewport. [Required Minimum Functionality](https://developers.google.com/youtube/terms/required-minimum-functionality)
- Each Live Chat embed needs an `embed_domain` that matches the hosting page. [Use Live Chat during your live stream or Premiere](https://support.google.com/youtube/answer/2524549?hl=en)
- Live Chat embed is unavailable on mobile web. [Use Live Chat during your live stream or Premiere](https://support.google.com/youtube/answer/2524549?hl=en)
- Live Chat exists only while the broadcast is active. [liveChatMessages resource](https://developers.google.com/youtube/data/reference/rest/v3/liveChatMessages)

Not documented in the official sources used here:

- A maximum number of IFrame players on one page
- A maximum number of Live Chat iframes on one page
- Whether several Live Chat iframes on one page are supported
- Whether several unmuted players may play at once after a user gesture

The iOS helper library’s “does not support concurrent video playback in multiple YTPlayerView instances” note applies to that native iOS library, not to a website using the IFrame Player API. [YouTube Helper Library for iOS](https://developers.google.com/youtube/data/guides/ios_youtube_helper)

## Implications for later tickets

These are constraints from the sources, not product decisions.

- Use the official IFrame player for each YouTube Watch. Drive pause, play, seek, mute, and per-Watch volume through IFrame API methods on that Watch’s player.
- Start extra Watches without autoplay. Required Minimum Functionality allows only one autoplaying YouTube player on the page.
- Keep every player at least 200×200, and large enough for controls. Phone layout that stacks players still has to meet that size.
- Set `playsinline=1` if lives and VODs should play inline on iPhone browsers.
- Provide `HTTP Referer` / do not suppress it. Set `origin` when using the IFrame API.
- Live Chat is a separate iframe, desktop web only, with `embed_domain` equal to the Stage’s host. Phone Stage cannot rely on embedded Live Chat.
- Official Help does not confirm that embedded Live Chat can send. Plan for a Watch-on-YouTube path if sending from the Stage is required.
- After a live ends, Live Chat ends. VOD comments and chat replay are not documented as embeddable.
- Do not promise that a Stage Watch increments the public view count or the concurrent viewer count. Autoplay does not increment views. Concurrent-viewer inclusion of embeds is undocumented.
- Do not invent a YouTube viewer count. If the Stage shows a count from the Data API, it must be YouTube’s number, not a Stage-local recount.
- Domain tickets still need real `embed_domain` and `origin` values for localhost, Vercel previews, staging, and production. Help requires a match and does not list those hosts.
