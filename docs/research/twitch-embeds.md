# What Twitch embeds allow and require for a multi-Watch Stage

Research for [issue 2](https://github.com/tqg5/multiwatch/issues/2). Primary sources only: Twitch developer docs, the Twitch Developer Services Agreement, and Twitch’s own announcements. Each claim cites the page that owns it. Where those pages disagree, both wordings are recorded. Where a topic is not documented, that gap is stated rather than filled from secondary write-ups.

This note is about official Twitch embeds. A Watch is one live channel or one VOD. Clips are documented because the embed guides cover them; they are not a Watch in the glossary.

## Answer in brief

A public multi-Watch Stage can use official Twitch embeds for live channels and VODs, with per-Watch volume, pause, play, and VOD seek, if it uses the interactive JavaScript player (`Twitch.Player` or `Twitch.Embed.getPlayer()`). The non-interactive iframe has no playback API. Every video embed must be at least 400×300, unobscured, on HTTPS (localhost excepted), and must declare `parent` domains. Official chat is a live-channel iframe or the combined live layout; VOD chat replay is not supported in the combined embed, and the standalone chat guide documents only a channel chat URL. Twitch’s embed docs do not say whether an official embed increments concurrent viewer count. Ads inside the player must not be blocked or obscured. Autoplay defaults to on for live and VOD, needs minimum size and visibility, and cannot start on mobile without a user gesture. Twitch documents no numeric cap on several players or chats on one page; the practical constraints are the per-embed size, visibility, autoplay, and mobile rules.

## Sources

| Source | URL |
| --- | --- |
| Embedding Twitch (requirements) | https://dev.twitch.tv/docs/embed/ |
| Video & Clips | https://dev.twitch.tv/docs/embed/video-and-clips/ |
| Chat | https://dev.twitch.tv/docs/embed/chat/ |
| Embedding Everything | https://dev.twitch.tv/docs/embed/everything/ |
| Documentation changelog | https://dev.twitch.tv/docs/change-log |
| Developer Services Agreement | https://www.twitch.tv/p/en/legal/developer-agreement/ |
| Trademark Guidelines | https://www.twitch.tv/p/en/legal/trademark/ |
| Get Streams | https://dev.twitch.tv/docs/api/reference/#get-streams |
| Get Videos | https://dev.twitch.tv/docs/api/reference/#get-videos |
| Getting Videos | https://dev.twitch.tv/docs/api/videos/ |
| Creating Clips / Get Clips | https://dev.twitch.tv/docs/api/clips |
| Clips API reference | https://dev.twitch.tv/docs/api/reference/#get-clips |
| 2020 parent/HTTPS announcement | https://discuss.dev.twitch.com/t/twitch-embedded-player-updates-in-2020/23956 |
| 2020 migration timeline | https://discuss.dev.twitch.com/t/twitch-embedded-player-migration-timeline-update/25588 |
| 2023 autoplay announcement (blog) | https://blog.twitch.tv/en/2023/10/20/everything-we-announced-at-twitchcon-las-vegas/ |
| 2023 autoplay announcement (forum) | https://discuss.dev.twitch.com/t/update-regarding-twitch-video-embed-autoplay-functionality/49232 |
| 2017 combined-embed announcement | https://blog.twitch.tv/en/2017/10/26/the-full-twitch-experience-now-available-as-an-embed-a0e3514ad72c/ |
| 2016 Flash embed deprecation | https://blog.twitch.tv/en/2016/08/15/flash-player-embed-deprecation-73a5df60f0df/ |

---

## 1. Interactive player versus iframe

Twitch documents three embed techniques for video: a non-interactive iframe for live streams and VODs, an interactive JavaScript player for live streams and VODs, and a non-interactive iframe for clips. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

The 2016 deprecation post states the same split: the interactive embed has a JavaScript API; the non-interactive embed does not. [Flash player embed deprecation](https://blog.twitch.tv/en/2016/08/15/flash-player-embed-deprecation-73a5df60f0df/)

The Developer Services Agreement requires the embeddable player for all Twitch video content. Any other player or system needs Twitch’s prior written permission. [Developer Services Agreement, Schedule 1, Embeddable Experiences](https://www.twitch.tv/p/en/legal/developer-agreement/)

### HTTPS

Domains that use Twitch embeds must use SSL certificates. [Embedding Twitch, requirement 1.1](https://dev.twitch.tv/docs/embed/)

The 2020 announcement said Twitch embeds can only be embedded on HTTPS sites. [Twitch Embedded Player Updates in 2020](https://discuss.dev.twitch.com/t/twitch-embedded-player-updates-in-2020/23956)

Twitch staff later stated that `localhost` is a valid `parent` and HTTPS is not enforced for local embeds; `127.0.0.1` is also a valid local `parent`. [Twitch Embedded Player Updates in 2020, staff reply](https://discuss.dev.twitch.com/t/twitch-embedded-player-updates-in-2020/23956) The migration timeline post added that `localhost` and the `127.0.0.0/8` range would accept HTTP and any port, and that the port must not be written in the `parent` value. [Twitch Embedded Player Migration - Timeline Update, staff reply](https://discuss.dev.twitch.com/t/twitch-embedded-player-migration-timeline-update/25588)

### `parent`

Twitch requires embed users to declare where the embed is used with `parent`. It may be an iframe query parameter or a property on the JavaScript embed object. Domains that omit it get a playback error that sends the viewer to Twitch. [Embedding Twitch, requirement 1.2](https://dev.twitch.tv/docs/embed/)

For the non-interactive live/VOD iframe, `parent` is required, and there must be one `parent` key for each domain the site uses. [Video & Clips, iframe attributes](https://dev.twitch.tv/docs/embed/video-and-clips/)

For the clip iframe, `parent` is likewise required, one key per domain. The clip example repeats `parent` for a second domain. [Video & Clips, clip iframe](https://dev.twitch.tv/docs/embed/video-and-clips/)

For chat, a `parent` is needed for each domain the site is hosted or embedded on. Multiple `parent` parameters may appear in the URL. [Chat](https://dev.twitch.tv/docs/embed/chat/)

The interactive player table says `parent` is a string array and is “only required if your site is embedded on any domain(s) other than the one that instantiates the Twitch embed.” [Video & Clips, interactive required parameters](https://dev.twitch.tv/docs/embed/video-and-clips/) Embedding Everything uses the same “required if your site is embedded on any domain(s) other than the one that instantiates the Twitch embed” wording. [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

The 2020 announcement explains that split: for iframe embeds, `parent` is the full domain, including any subdomain such as `www`; for JavaScript embeds, the site that loads `v1.js` is added automatically, so a single-domain JavaScript embed need not list itself. Extra ancestor domains still must be listed. Wildcards such as `*.example.com` are not accepted. [Twitch Embedded Player Updates in 2020](https://discuss.dev.twitch.com/t/twitch-embedded-player-updates-in-2020/23956)

The overview requirement 1.2 still says domains that do not specify `parent` trigger a playback error. [Embedding Twitch](https://dev.twitch.tv/docs/embed/) Later tickets that pick `parent` values for localhost, Vercel previews, staging, and production should treat iframe and chat embeds as needing an explicit `parent` for every host, and treat JavaScript embeds as auto-including the instantiating host while still needing every extra ancestor.

### Minimum size

Embedded video windows must be at least 400×300 pixels. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

For live/VOD iframes, interactive players, and clip iframes, width minimum is 400 and height minimum is 300. Width and height may be pixels or a percentage string. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/) Embedding Everything uses the same 400 and 300 minima. [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

Embeds must adhere to the minimum height and width in their attribute tables. [Embedding Twitch, requirement 1.4](https://dev.twitch.tv/docs/embed/) The changelog records that on 2025-08-14 the embed guides were updated to standardize minimum size requirements and note autoplay requirements. [Documentation changelog](https://dev.twitch.tv/docs/change-log)

The chat embed table lists height and width as optional, in pixels or percent, and does not state a minimum. [Chat](https://dev.twitch.tv/docs/embed/chat/)

A phone Stage that stacks several Watches must still keep each video embed at least 400×300. That is a layout constraint from the size rule, not a documented player-count cap.

### Embeds must not be obscured

Embeds must use only Twitch-approved player elements and should not be obscured in any way by other page elements. Certain features, such as sending chat messages, may be disabled if the iframe is obscured or not visible. [Embedding Twitch, requirement 1.3](https://dev.twitch.tv/docs/embed/) The changelog records that on 2021-08-30 the embed introduction was updated to say certain features may be disabled if the iframe is obscured. [Documentation changelog](https://dev.twitch.tv/docs/change-log)

The Developer Services Agreement says: do not modify, replace, interfere with, limit, block, cover, or obscure the functionality of embeddable experiences, including advertisements within the player, or the Twitch Marks. [Developer Services Agreement, Schedule 1](https://www.twitch.tv/p/en/legal/developer-agreement/)

Autoplay also requires visibility. See section 5.

Custom Stage chrome (volume, pause, Forefront switcher) must sit outside the embed rectangle. Overlaying controls on the player would violate the obscure/cover rules.

### Interactive versus iframe for Stage controls

The non-interactive iframe documents only `autoplay`, `muted`, and `time` as optional query parameters. It does not document `setVolume`, mute toggles after load, pause, play, or seek. [Video & Clips, non-interactive iframe](https://dev.twitch.tv/docs/embed/video-and-clips/)

The interactive player documents a synchronous playback API (`pause`, `play`, `seek`, `setChannel`, `setVideo`, `setCollection`, `setQuality`) and a volume API (`getMuted`, `setMuted`, `getVolume`, `setVolume`). Volume is a float from 0.0 to 1.0. Mute is independent of the volume setting. [Video & Clips, interactive APIs](https://dev.twitch.tv/docs/embed/video-and-clips/)

Embedding Everything can retrieve the same player API with `getPlayer()` after `Twitch.Embed.VIDEO_READY`. [Embedding Everything, programmatic access](https://dev.twitch.tv/docs/embed/everything/)

Per-Watch volume, pause/play, and VOD rewind therefore require the interactive player (standalone `Twitch.Player`, or `Twitch.Embed` plus `getPlayer()`). The non-interactive iframe cannot drive those controls from the host page.

Clips do not support the JavaScript interactive embed. [Video & Clips, clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

---

## 2. Live channel versus VOD versus clip

### How each is addressed

Live stream: iframe `src` `https://player.twitch.tv/?channel=<channel name>&parent=<domain>`. Interactive player: `channel` option. If `channel` is set together with `video` and/or `collection`, only `channel` is used. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

VOD: iframe `video` is a video ID and, in the iframe player, must have a `v` prefix (example `video=v40464143`). Interactive player: `video` option; the interactive example and Embedding Everything examples use IDs without requiring the `v` prefix in those tables. Past broadcasts, highlights, and uploads are all VODs. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/) [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

Collection: iframe `collection=<collection ID>`. If both `video` and `collection` are set, playback starts at that video if it is in the collection; otherwise the video plays and the collection is ignored. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

Clip: iframe `https://clips.twitch.tv/embed?clip=<slug>&parent=<domain>`. The clip is addressed by slug. Get Clips returns `embed_url` of the form `https://clips.twitch.tv/embed?clip=<slug>`. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/) [Creating Clips](https://dev.twitch.tv/docs/api/clips)

Combined embed: `channel` is “Name of the chat room and channel (live content only).” `video` is a VOD ID. `collection` plays a VOD collection. [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

Standalone chat: `https://www.twitch.tv/embed/<channel>/chat?parent=<parent>`. The documented URL is keyed by channel name. [Chat](https://dev.twitch.tv/docs/embed/chat/)

### Playback APIs

| API | Live channel | VOD | Clip |
| --- | --- | --- | --- |
| Host-page `setVolume` / `getVolume` | Interactive player only | Interactive player only | Not documented; clips have no interactive embed |
| Host-page `setMuted` / `getMuted` | Interactive player only | Interactive player only | Not documented |
| Initial `muted` query/option | Yes; default `false` | Yes; default `false` | Yes; default `false` |
| `pause()` / `play()` | Interactive player | Interactive player | Not documented |
| `seek(timestamp)` | Documented: does not work for live streams | Yes, seconds | Not documented |
| `time` start offset | Iframe lists `time`; interactive `time` is “only valid for Video on Demand content” | Yes | Not documented |
| `getCurrentTime` / `getDuration` / `getVideo` | Documented as VOD-only | Yes | Not documented |
| `getChannel` | Live only | Documented as not for VODs | Not documented |

Sources: [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/). The changelog records that on 2021-08-30 the `seek` description and the `SEEK` event were updated. [Documentation changelog](https://dev.twitch.tv/docs/change-log)

`Twitch.Player.SEEK` fires when the viewer uses player controls to seek a VOD, when `seek()` is called, or when live playback seeks to sync up after being paused. [Video & Clips, events](https://dev.twitch.tv/docs/embed/video-and-clips/)

`Twitch.Player.PLAYBACK_BLOCKED` usually fires after unmuted autoplay or an unmuted programmatic `play()`. [Video & Clips, events](https://dev.twitch.tv/docs/embed/video-and-clips/)

Live Watches can be paused and played through the interactive API. They cannot be rewound with `seek`. After a live pause, playback may seek to sync. VOD Watches can pause, play, and seek. Clip embeds have no documented host-page playback API.

---

## 3. Chat embed

### Addressing and requirements

Standalone chat is an iframe: `https://www.twitch.tv/embed/<channel>/chat?parent=<parent>`. [Chat](https://dev.twitch.tv/docs/embed/chat/)

If the iframe uses `sandbox`, these keywords must be included for Twitch features to work: `allow-storage-access-by-user-activation allow-scripts allow-same-origin allow-popups allow-popups-to-escape-sandbox allow-modals`. The changelog records `sandbox` for embedded chat on 2021-01-08. [Chat](https://dev.twitch.tv/docs/embed/chat/) [Documentation changelog](https://dev.twitch.tv/docs/change-log)

Sending chat may be disabled if the iframe is obscured or not visible. [Embedding Twitch, requirement 1.3](https://dev.twitch.tv/docs/embed/)

### Login, follow, subscribe, sending

Embedding Everything: users of embedded Twitch authenticate the same way as on the Twitch website. Logged-in users can chat, follow, or subscribe. If they try those actions while logged out, they are prompted to log in or create a Twitch account. The combined embed shows Sign In, Follow, and Subscribe overlays; some actions open a pop-up. [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

The 2017 announcement said the combined iframe lets viewers watch, chat, follow, and subscribe without leaving the embed, and that the combined option was then the only way to bring engagement and monetization to another site. Standalone video and chat embeds remained available. [The full Twitch experience, now available as an embed](https://blog.twitch.tv/en/2017/10/26/the-full-twitch-experience-now-available-as-an-embed-a0e3514ad72c/)

The standalone Chat guide does not document login, sending, emotes, or a JavaScript chat API. It documents the iframe URL, `parent`, size, and `sandbox`. [Chat](https://dev.twitch.tv/docs/embed/chat/)

The Developer Services Agreement treats chat as essential. If a service authenticates end users, the authentication method must sit in a clear and conspicuous location. Chat-bot rules in that schedule apply to bots, not to the official chat iframe. [Developer Services Agreement, Schedule 1, Chat](https://www.twitch.tv/p/en/legal/developer-agreement/)

A Stage with no site accounts can leave chat login on Twitch: the combined embed documents that flow. The standalone chat iframe is the documented way to show one channel’s chat beside a separate video player; its login and send behaviour is implied by the obscure-iframe rule and by the combined-embed authentication text, and is not restated on the Chat page.

### Emotes

None of the embed guides (Video & Clips, Chat, Embedding Everything) document emote rendering, emote pickers, or third-party emotes inside the official chat embed.

The Developer Services Agreement states that Program Materials do not include global emotes or Cheermotes from twitch.tv. [Developer Services Agreement, Program Materials definition](https://www.twitch.tv/p/en/legal/developer-agreement/)

The Trademark Guidelines say that without express permission, Twitch does not allow use of emotes. [Trademark Guidelines](https://www.twitch.tv/p/en/legal/trademark/)

The official chat embed is the documented way to show Twitch chat. Building a custom chat that re-hosts Twitch emotes is outside what these sources authorize.

### VOD chat replay

Embedding Everything: for `video`, “Chat replay is not supported.” For `collection`, “Chat replay is not supported.” `layout` `video-with-chat` is the default when `channel` is provided and is “only supported for live content.” If `channel` is not provided, the default layout is `video` and chat is omitted. [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

The standalone Chat guide documents only `/embed/<channel>/chat`. It does not document a VOD or `video=` chat URL. [Chat](https://dev.twitch.tv/docs/embed/chat/)

Official documented embeds therefore provide live chat for a live channel Watch. They do not document VOD chat replay for a VOD Watch.

### Mobile behaviour

The Chat guide does not document mobile-specific chat behaviour. [Chat](https://dev.twitch.tv/docs/embed/chat/)

Embedding Everything: `video-with-chat` shows video and chat side by side; at narrow sizes, chat renders under the video player. That layout is live-only. [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

Video playback on mobile cannot start without user interaction. See section 5. That rule is about the video player, not about chat.

A phone Stage that keeps one Forefront chat visible is compatible with the documented embeds. Twitch does not document a chat-embed behaviour unique to phones beyond the combined layout’s narrow-size stacking.

---

## 4. Viewer counting, ads, and video spots

### Whether official embeds count as viewers

The embed guides do not state that an official embed increments a channel’s concurrent viewer count, and they do not state that it does not.

Get Streams `viewer_count` is “The number of users watching the stream.” The field documentation does not mention embeds. [Get Streams](https://dev.twitch.tv/docs/api/reference/#get-streams)

Get Videos `view_count` is “The number of times that users have watched the video.” The field documentation does not mention embeds. Video & Clips says duration, view count, and channel for a VOD are available via Get Videos. [Get Videos](https://dev.twitch.tv/docs/api/reference/#get-videos) [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

The Developer Services Agreement allows Twitch to disable autoplay when a primary purpose of the embed placement is to inflate viewer count on a Twitch channel. That sentence treats viewer-count inflation as a possible embed abuse; it does not define when a legitimate embed is counted. [Developer Services Agreement, Schedule 1](https://www.twitch.tv/p/en/legal/developer-agreement/)

In 2020, Twitch staff said the parent-parameter update would not affect dashboard analytics. That reply is about the migration, not a counting specification. [Twitch Embedded Player Migration - Timeline Update, staff reply](https://discuss.dev.twitch.com/t/twitch-embedded-player-migration-timeline-update/25588)

Later tickets cannot honestly promise that a Stage Watch increments Twitch’s concurrent viewer count. The official sources do not specify that rule. Showing Get Streams `viewer_count` or Get Videos `view_count` is a separate API read of Twitch’s own numbers.

### Ads and video spots

The embed guides do not describe preroll, midroll, or other ad formats inside the embedded player.

The Developer Services Agreement forbids blocking, covering, or obscuring advertisements within the player. [Developer Services Agreement, Schedule 1](https://www.twitch.tv/p/en/legal/developer-agreement/)

In May 2020, a developer asked whether the embed migration would bring ads back, saying ads were not showing on embeds. Twitch staff replied: “The inclusion of ads is not part of this migration, however we will continue to explore revenue opportunities for our creators in future updates.” [Twitch Embedded Player Migration - Timeline Update, staff reply](https://discuss.dev.twitch.com/t/twitch-embedded-player-migration-timeline-update/25588)

Current embed docs still do not document ad behaviour in embeds. The binding current rule is the Agreement: if ads appear in the player, the host page must not interfere with them. Whether a given live or VOD embed currently serves ads is not specified on the embed pages.

The Ads API (Get Ad Schedule, Start Commercial) is a broadcaster API. It is not an embed API. [API Reference, Ads](https://dev.twitch.tv/docs/api/reference/)

---

## 5. Autoplay, muted start, and mobile playback

### Defaults and conditions

For live/VOD iframes, interactive players, and Embedding Everything: `autoplay` defaults to `true`. If `true`, the video starts without a click. Minimum size and visibility are necessary for autoplay. On mobile devices, video cannot be played without user interaction. `muted` defaults to `false`. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/) [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

For clips, `autoplay` defaults to `false`. The same minimum-size, visibility, and mobile-interaction rules apply. `muted` defaults to `false`. [Video & Clips, clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

The 2021-01-08 changelog said autoplay documentation was updated to note the default is `false`. Current live/VOD tables say default `true`. Current clip tables say default `false`. Use the current tables. [Documentation changelog](https://dev.twitch.tv/docs/change-log) [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

Unmuted autoplay or an unmuted programmatic `play()` can fire `PLAYBACK_BLOCKED`. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)

A Stage rule that new Watches start muted matches the documented `muted` option and reduces blocked unmuted autoplay. The docs still require a user gesture on mobile even when muted.

### Policy: autoplay only when the embed is a focus of the page

On 20 October 2023 Twitch announced a policy change: autoplay is prohibited when the Twitch stream is not a substantive or meaningful component of the page; non-compliant sites would have autoplay disabled from 15 November 2023. [Everything We Announced at TwitchCon Las Vegas](https://blog.twitch.tv/en/2023/10/20/everything-we-announced-at-twitchcon-las-vegas/) The developer-forum announcement said a domain-wide autoplay disable covers the domain and all subdomains. [Update Regarding Twitch Video Embed Autoplay Functionality](https://discuss.dev.twitch.com/t/update-regarding-twitch-video-embed-autoplay-functionality/49232)

The Developer Services Agreement encourages autoplay where the embed is a focus of the user experience. Twitch may disable autoplay when the embed is hidden, obscured, or located at the bottom of a page, and/or where a primary purpose is to inflate viewer count. [Developer Services Agreement, Schedule 1](https://www.twitch.tv/p/en/legal/developer-agreement/)

A Stage whose purpose is watching the embeds is the use the Agreement encourages. Hidden or off-screen Watches on a phone Stage still need to meet visibility rules if they are expected to autoplay.

### Mobile

On mobile, video cannot be played without user interaction, even when `autoplay` is true. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/) [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

The embed docs do not document a separate mobile limit on the number of simultaneous players. They document the user-gesture requirement for each playback start.

---

## 6. Several players or chats on one page

The embed requirements, Video & Clips, Chat, and Embedding Everything do not state a maximum number of players or chat iframes on one page. [Embedding Twitch](https://dev.twitch.tv/docs/embed/) [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/) [Chat](https://dev.twitch.tv/docs/embed/chat/) [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

Documented constraints that still apply to every embed on a crowded Stage:

- Each video embed at least 400×300. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)
- Each embed unobscured and visible; chat send may disable if obscured. [Embedding Twitch](https://dev.twitch.tv/docs/embed/)
- Autoplay needs minimum size and visibility; mobile needs a user gesture. [Video & Clips](https://dev.twitch.tv/docs/embed/video-and-clips/)
- HTTPS and `parent` for the host. [Embedding Twitch](https://dev.twitch.tv/docs/embed/)
- Combined `video-with-chat` is one live channel plus its chat in one embed; it is not a documented multi-channel layout. [Embedding Everything](https://dev.twitch.tv/docs/embed/everything/)

The Agreement prohibits embeds on sites that attempt to replicate the Twitch experience without offering additional content or data of substantial value on the same page. A multi-Watch Stage is additional layout and controls around official embeds; the prohibition is about cloning Twitch itself. [Developer Services Agreement, Schedule 1](https://www.twitch.tv/p/en/legal/developer-agreement/)

The Agreement also prohibits embedding in exchange for compensation from a content provider on a site the provider does not own, and prohibits transmitting embeddable experiences through an advertising network. Advertising on the same site is permitted if other content or data of substantial value appears on the same page. [Developer Services Agreement, Schedule 1](https://www.twitch.tv/p/en/legal/developer-agreement/)

No official source documents a hard Watch cap. A later spec can warn at an excessive count without contradicting these docs. Each added Watch still has to meet the per-embed size and visibility rules.

---

## Implications for later tickets

These are consequences of the sources above, not product decisions.

- Playback and chat can stay on official embeds. Custom players are forbidden without written permission.
- Per-Watch volume, pause/play, and VOD seek need the interactive player API. Iframe-only embeds cannot do that from the host page.
- Live rewind is not available through `seek`. Live pause/play is.
- Each video tile must remain at least 400×300 and unobscured. Stage controls belong outside the player.
- `parent` must list every production, staging, preview, and local host that serves the Stage. Iframe and chat embeds need those values explicitly. JavaScript embeds auto-include the instantiating host.
- Official documented chat is live channel chat. VOD chat replay is not supported in Embedding Everything and is not documented for the standalone chat iframe.
- Viewer-count promises cannot be made from these sources. Ads, if present in the player, must not be blocked.
- New Watches can start with `muted=true`. Mobile still needs a user gesture to start playback.
- Twitch documents no numeric limit on several players or chats on one page.

## Gaps (not documented in the primary sources)

- Whether an official embed increments concurrent `viewer_count`.
- Whether current embeds serve preroll or midroll ads.
- Emote behaviour inside the official chat iframe.
- Standalone chat login, send, and mobile UI details.
- A documented VOD chat-replay embed URL.
- A documented maximum number of embeds per page.
- Chat minimum width or height.
