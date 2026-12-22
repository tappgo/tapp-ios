# Changelog

All notable changes to the TappGo iOS SDK are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

One version covers all three frameworks — `Tapp`, `TappLiveActivities`, `TappWidgets` — and every release
rebuilds all three. A version's section names, under its own heading, each framework that changed; a framework
with no heading in a section shipped in that version rebuilt from unchanged source.

## [2.8.0] — 2026-12-22

Your app can show a layer of a widget's Layer Switcher. Your code does not need to change.

### Tapp

#### Added

- **`TappBridge.showWidgetLayer(json:)` is `TappWidgets.showLayer` for wrappers.**

### TappWidgets

#### Added

- **`TappWidgets.showLayer(widgetID:entryID:layerID:)` shows one layer of a widget's Layer Switcher.**

#### Improved

- **Several countdowns on one widget screen each end on time.**

### What to change

- **Build your app with Xcode 26 or later.**

## [2.7.0] — 2026-12-16

Improvements to taps on widgets and Live Activities, to how a Live Activity shows its design, to how the SDK keeps Tapp
up to date with your app's Live Activities, to the space Live Activity templates take and to keeping the previous
user's content cleared, and diagnostics about the SDK's own code. No API changed.

### Tapp

#### Added

- **The SDK sends Tapp diagnostics about its own code, so we can keep improving its reliability.**

#### Improved

- **`TappBridge.handleURL(json:)` answers `{"ok":true,"value":{"handled":true}}` for a Live Activity's URL whenever
  `TappLiveActivities` is linked.**

### TappWidgets

#### Improved

- **A widget responds to a tap right away, whenever it is tapped.**
- **After `Tapp.logout()`, or `Tapp.setUserID(_:)` with a different user, the previous user's widget content
  stays cleared.**

### TappLiveActivities

#### Improved

- **The SDK keeps Live Activity templates in less space in your App Group.**
- **A tap on a Live Activity is recorded once, even when its URL reaches `Tapp.handleURL(_:)` before you configure the
  SDK at launch.**
- **A Live Activity's design is centred in the expanded Dynamic Island.**
- **A Live Activity shows its minimal design in the Dynamic Island whenever iOS 27 limits the island's width.**
- **Each time your app returns to the foreground, the SDK brings Tapp up to date with your app's Live Activity push
  tokens and with the Live Activities that ended.**
- **The SDK keeps each Live Activity push token, and each report that a Live Activity ended, until Tapp has received
  it.**
- **The SDK's report that a Live Activity ended names the campaign it belongs to.**
- **After `Tapp.logout()`, or `Tapp.setUserID(_:)` with a different user, the previous user's Live Activity content
  stays cleared.**
- **A Live Activity shows its design, with its images, as soon as your app has downloaded them.**
- **The SDK brings Tapp up to date as soon as the user turns Live Activities on or off for your app.**

## [2.6.1] — 2026-11-22

A widget or Live Activity looks exactly as it was designed in the back office when the device's language reads right
to left, such as Hebrew or Arabic. No API changed, and nothing changes in a left-to-right language. `Tapp` changed;
`TappWidgets` and `TappLiveActivities` were rebuilt from unchanged source.

### Tapp

- **A screen keeps its designed layout in a right-to-left language.** Positions, the order of side-by-side components, a
  progress bar's fill and a rotation are drawn as in the back office, and a text still reads in its own language.
  VoiceOver moves through the screen in the same order. In the Dynamic Island, iOS still decides which side the compact
  leading and trailing views sit on.

## [2.6.0] — 2026-11-22

A widget can now show a gauge whose needle the Tapp server moves for each player: the back office gives an image a
pivot of its own, and a remote update can set its angle. No API changed, and an app sees no difference until its
campaign uses it. Apps on a wrapper (Unity, React Native) get it with the wrapper release that pins this version, with
nothing to call. `Tapp` and `TappWidgets` changed; `TappLiveActivities` was rebuilt from unchanged source.

### Tapp

- **A component can turn and scale about a point of its own.** The back office sets the pivot (`anchor`), for example
  a needle's hub; without one a component turns about its centre, as before. Any angle is drawn, a full turn and more
  included. A spinning wheel still turns about its centre.

### TappWidgets

- **The server can turn a component the back office marked editable.** A remote update may now set its angle
  (`degrees`) beside a countdown duration and a text. No call in your app does that, and
  `setRemoteUpdateParameters(widgetID:parameters:)` is unchanged.

## [2.5.1] — 2026-11-17

A Live Activity's update token now reaches Tapp while your app is closed, also when your app configures Tapp only
once it is on screen, as a Unity game does — so Tapp can update and end a card it started without waiting for the
player to open the app. No API changed, and an app that configures at launch sees no difference.
`TappLiveActivities` and `Tapp` changed; `TappWidgets` was rebuilt from unchanged source.

### TappLiveActivities

- **The update token is reported from the background launch iOS grants.** When Tapp starts a card while your app is
  closed, or the player allows Live Activities from the card, iOS launches your app in the background for a few
  seconds. If your app has called `TappLiveActivities.configure` before, the SDK reports the card's update token in
  that launch and does nothing else. iOS hands the token over only once the player has allowed Live Activities.
- **Your configure stays in charge.** An app that stops calling it stops this too, a few seconds after it next comes
  on screen without it. With no user signed in, nothing is sent.

### Tapp

- Internal support for the above. No API change.

## [2.5.0] — 2026-11-12

Moving to this SDK from an earlier widget keeps the widgets your players placed. iOS knows a placed
widget by its extension's bundle identifier and its `kind`: keep both — declare the old kind with
`TappSmallWidget(kind:)` or `TappMediumWidget(kind:)` — and every widget already on a Home Screen is drawn by this
SDK after the update. Two initializers were added; nothing was removed or renamed, and an app that does not use them
sees no change. `TappWidgets` changed; `Tapp` and `TappLiveActivities` were rebuilt from unchanged source.

### TappWidgets

- **`TappSmallWidget(slot:kind:)` and `TappMediumWidget(slot:kind:)` declare a widget under a kind you already
  shipped.** Keep the widget extension's bundle identifier and pass your previous widget's kind (for example
  `"PlayableWidget"`): the widgets your players placed show this SDK's widget after the update, with nothing for them
  to do. Only for a kind you already shipped — an app that started on this SDK passes none. One kind keeps one size.
  A blank kind declares the SDK's own.
- **A widget switched to another campaign draws the new campaign right away**, whatever the two campaigns'
  configuration versions.

## [2.4.0] — 2026-11-01

The server can now edit a widget. Your app stores key/value parameters once with
`TappWidgets.setRemoteUpdateParameters(widgetID:parameters:)`; from then on a placed widget sends them to the Tapp
server on the cadence its configuration names and applies the countdown and text edits the answer carries, exactly
as `setCountdownDuration` and `setText` would. One symbol and one bridge member were added; nothing was removed or
renamed, and an app that does not call the new member sees no change. Apps on a wrapper (Unity, React Native,
Flutter, Cordova) change no code until their wrapper binds the member. `Tapp` and `TappWidgets` changed;
`TappLiveActivities` was rebuilt from unchanged source.

### Tapp

- **The bridge gains `setWidgetRemoteUpdateParametersWithJSON:`**, taking `{"widgetID":"…","parameters":{"k":"v"}}`
  — both keys required, `parameters` an object of strings that may be `{}` — and answering
  `{"ok":true,"value":{"changed":true}}`, or `changed: false` when the same map was already stored and below the
  runtime floor. A value that is not a string is `invalidRequest` naming the key. Every other bridge member is
  unchanged.
- Three per-widget App Group keys were added for the feature (the cached policy document, the stored parameters —
  encrypted at rest — and the ask schedule). They are purged on `logout()` with the rest of the widget's cache.

### TappWidgets

- **`TappWidgets.setRemoteUpdateParameters(widgetID:parameters:)` stores the parameters the widget sends the server
  when it asks for remote edits.** Synchronous and offline: it stores the map, bumps a revision and reloads the
  widget. Returns `true` when the map changed and `false` when the same map was already stored, so calling it on
  every foreground cannot defeat the server's cadence. Throws `notConfigured` before `Tapp.configure(_:)`, and
  `invalidConfiguration` for a blank or undeclared `widgetID`, a blank key, or a map over 8 KB encoded.
- **The widget asks on its own.** When its configuration points at a `remoteUpdate` document — a `{id, key}` resource
  beside `assetCatalog`, fetched from `v1/widgets/{id}/remoteUpdate` and cached by key like the catalog — a placed
  widget `POST`s `{"language":…,"parameters":{…}}` to `v1/widgets/{id}/remote-update` from its own timeline build
  whenever its schedule says so: `{"policy":"hourly"}`, `{"policy":"daily","hour":9}` (UTC, optional `minute`), or
  `{"policy":"at","date":"…"}` once. A change of parameters or of the document's key asks on the next build; a
  failed ask is retried no sooner than fifteen minutes later; never two asks closer than that. The widget applies
  each edit the reply names (`{"entryId","nodeId","seconds"}` or `{"entryId","nodeId","text"}`) exactly as the two
  setters would — a countdown edit restarts the clock — skips an item it cannot apply, and schedules its next build
  for the next due time. The app process sends nothing. A campaign without the document never asks.
- **`TappWidgets.storedRemoteUpdateStateForDebugging(widgetID:)`**, `DEBUG`-only like its two siblings: the stored
  parameters, the cached policy document and the schedule the widget's last build left, as strings a harness prints.

## [2.3.0] — 2026-10-19

Content in the player's language, and content that varies from one draw to the next. `Tapp.setLanguage(_:)` chooses
the language Tapp content is requested in, and an image or a text the back office publishes as a **pool** draws one of
its elements at random each time the content is drawn. One symbol and one bridge member were added; nothing was
removed or renamed, and there is nothing to do on your side beyond the version unless your app lets the player pick a
language. Apps on a wrapper (Unity, React Native, Flutter, Cordova) change no code. All three frameworks changed.

### Tapp

- **`Tapp.setLanguage(_:)` sets the language Tapp content is requested in, overriding the device's.** Without it the
  SDK asks for the device's first preferred language and the server serves the closest language the content is
  published in, or its base language when there is none. Pass a BCP 47 tag such as `"he"` or `"pt-BR"`, sent as given;
  `nil`, or an empty or blank tag, follows the device again. The value is stored app-wide and **kept across
  `logout()`**, like the device's own settings; setting the value the SDK already has does nothing. Today only widget
  content is published per language, so only `TappWidgets` reads it (below); a Live Activity is unaffected. Device
  registration reports the override in place of the device's language. Throws `TappError.notConfigured` before
  `Tapp.configure(_:)`.
- **The bridge gains `setLanguageWithJSON:`**, taking `{"language":"he-IL"}`, or `{"language":""}` to follow the
  device, and answering `{"ok":true}`. The key is required: a request without it, or with `null`, is `invalidRequest`,
  so a wrapper that drops the field by mistake cannot reset the player's choice. Every other bridge member is
  unchanged.
- **An image or a text published as a pool draws one of its elements at random.** The back office can now publish an
  image's `asset` as an array of names, or a text's `text` as an array of strings. The SDK picks one element of each
  pool, each pool on its own, whenever the content is resolved for drawing, and fetches and caches every element's
  artwork so any of them can draw offline. A plain image or text decodes and draws exactly as before.

### TappWidgets

- **A widget's content is fetched in the player's language.** Every config request now names a language — the one
  set with `Tapp.setLanguage(_:)`, else the app's first preferred language, so a per-app language chosen in Settings
  counts — and the server answers with the screens translated into the closest language the widget is published in.
  The cache remembers the language it was requested in: a change of language refetches at once, re-warming the
  configured widgets in the background and reloading their timelines once the new content is cached, and a cache
  written by an earlier version of the SDK names no language, so it is refetched once after the upgrade. A game under
  way finishes in the content it started in.
- **An edit made with `setText` or `setCountdownDuration` stays with the screen it was made on, in that language.** A
  translated screen is separate content, so after a language switch the edit is not shown there; make it again if it
  should show in the new language.
- **A pooled image or text is drawn once per timeline build**, so a timeline's dated snapshots show the same element;
  the next build draws again.

### TappLiveActivities

- **A pooled image or text in a Live Activity draws once per resolution of its content.** Every re-evaluation of the
  Lock Screen or the Dynamic Island within one resolution shows the same element, each window draws its own, and new
  content — or a new extension process — draws again. The Live Activity editor publishes no pools today; this keeps
  the rule the same as the widget's.
- **Live Activity content is not published per language**, so `Tapp.setLanguage(_:)` leaves a Live Activity as it is.

## [2.2.3] — 2026-10-15

An ordering improvement for apps on a wrapper (Unity, React Native, Flutter, Cordova): Live Activity calls for the
same activity run in the order they were made. Nothing was added, removed or renamed, and there is nothing to do
on your side beyond the version. Apps calling the Swift API directly are unaffected. `TappWidgets` has no code
changes; it is rebuilt with it.

### Tapp

- **`TappBridge` runs `startLiveActivity`, `updateLiveActivity` and `endLiveActivity` in the order they were
  called for the same activity** — the same `id` and `entryID` — so an end issued right behind a start follows
  it. Calls for different activities, and every other bridge member, run as before, so a call that must follow
  one of those is still chained off its completion. `activeLiveActivities()` reports what the system lists at
  the moment of the call: read it from the completion of the call it should reflect.

### TappLiveActivities

- **Names the activity each of its bridge commands belongs to**, which is what lets `Tapp` keep them in order.
  `TappLiveActivities.start`, `update` and `end` are unchanged: they are `async`, and Swift code already awaits
  one before calling the next.

## [2.2.2] — 2026-10-11

A widget link in your app's own URL scheme now reaches your app through `TappWidgets.pendingLink()`, plus three
widget refinements. Nothing was added, removed or renamed. **One thing to do on your side** if your app reads widget
links in `onOpenURL` (below). `TappLiveActivities` has no code changes; it is rebuilt with it.

### TappWidgets

- **A widget link in your app's own URL scheme now waits in `pendingLink()`.** A link whose scheme your app
  declares in `CFBundleURLTypes`, such as a Collect tap's claim link (`tapp://collect?…&token=…`), is handed
  straight to your app through `pendingLink()`, as a link with no scheme always has been, rather than through
  `onOpenURL`. A link in any other scheme is opened by iOS as before.
  **What to change:** read `pendingLink()` when your app becomes active and once more about half a second later,
  because the link is parked a few tens of milliseconds after activation. Keep the scheme declared: that is how
  the SDK recognises the link as your app's own. Hosts on a wrapper read the bridge's `pendingWidgetLink` the
  same way. Android already delivers every widget link there.
- **`validateToken` accepts any of your configured widget ids.** A claim link does not say which widget it came
  from, so the SDK asks under the widget on this device that minted the token, whichever of your ids you pass.
  Nothing changes for an app with one widget.
- **A widget drawn while offline fills in its pictures soon after the network returns.** It asks iOS to redraw
  it sooner, up to three times (iOS decides when; about five minutes later in practice), before going back to
  its regular refresh.

### Tapp

- **A widget's background covers the whole widget** when the widget's shape differs very slightly from its
  design's canvas, as a medium widget's does on some iPhones. A canvas of a clearly different shape keeps its
  margins, as before.

## [2.2.1] — 2026-10-05

Three Picture in Picture refinements in `TappWidgets`. Nothing was added, removed or renamed, and there is nothing to
do on your side beyond the version. `Tapp` and `TappLiveActivities` have no code changes; they are rebuilt with it.

### TappWidgets

- **A tap on the window's restore control delivers its deep link to `pendingLink()`.** A return from your app's
  icon closes the window within a second, usually with no link: iOS decides which return counts as a restore,
  and when it reports one the link is delivered.
- **Your app's own audio carries on when a presentation does not start.** With your app in front, the SDK
  leaves the audio session active and puts back only its category.
- **A start gives way to a user who has just come back to your app.** When the user returns while a start is
  under way, or your app stops the start before it finishes, the app stays in front and
  `startPictureInPicture` throws `TappError.pictureInPictureStartFailed`.

## [2.2.0] — 2026-10-04

A smaller SDK with more robust handling of server content. Nothing was added or renamed, and **five symbols
were removed from `Tapp`** (below) — if your app names one, that line needs updating. All three frameworks
changed. **One thing to do on your side** — the privacy manifest declares two more data types, so
your App Store privacy answers need them.

- **About 40% smaller.** The three frameworks together add roughly 1.5 MB to an App Store download where
  2.1.0 added 2.5 MB. The deployment floor is still iOS 15.0.
- **React Native, Cordova, Unity and Flutter hosts change no code** — only the version pin. The bridge has
  the same members, the same JSON and the same error codes. The App Store privacy answers below apply to
  them too: their iOS app ships the same frameworks.

### Tapp

- **Removed: `Tapp.isSupported`.** Use `if #available(iOS 17.2, *)` where you branched on it. You do not need
  either before calling the SDK: below iOS 17.2 every call still returns its neutral answer.
- **Removed: `Tapp.registerInteractionControls(_:)`, `TappInteractionControlProviding` and
  `TappInteractionRequest`.** They were the SDK's own wiring for widget taps, which `TappWidgets` sets up for
  you; there is nothing to replace them with and widget taps work as before.
- **Removed: `TappWidgetSize`.** No call ever took or returned one — you place `TappSmallWidget` and
  `TappMediumWidget` — so there is nothing to replace it with. Widgets already on a Home Screen are unaffected.
- **Privacy manifest: add Performance Data and Other Diagnostic Data to your App Store privacy answers.**
  Both are declared as linked to the user, not used for tracking, for App Functionality. They cover the
  remote diagnostics Tapp can switch on for an install: the memory a render used, a closed set of failure
  codes, and the device model and OS, app and SDK versions. Nothing your app authors, no user id and no
  token is part of them.
- **More robust handling of server content.** Content is checked as it is read, so every design draws
  predictably: a design is read to 32 levels of nesting, a mirror reflects other components and never itself,
  a number outside the device's range reads as absent, and an image is drawn when it has a valid size. A
  countdown runs for at most about 68 years and a text shows at most 1,024 characters — from the server or
  from `setCountdownDuration` and `setText`, whose return values are unchanged.
- A widget and your app stay on the same session after a member signs out and back in.
- An image that declares one side takes the other from the picture as it is drawn, so a photo stored with a
  quarter-turn rotation — the usual case for a portrait phone photo — keeps its proportions.
- Less memory after `Tapp.configure`, and the SDK opens no network session until its first request.

### TappWidgets

- **Ships its own privacy manifest**, declaring the two required-reason APIs it calls (System Boot Time and
  File Timestamp), as App Store uploads expect. Nothing to do on your side.
- **A widget drawing what your app pre-warmed sends no network request**, and the app's pre-warm now fetches
  the artwork of every screen the campaign declares. Moving to another screen — a tap, a countdown ending,
  `moveToEntry` — shows its images at once instead of downloading them in the extension. The first launch
  after a content change downloads more in the app.
- Lower memory in the widget extension: a render decodes each image once however many times it is drawn,
  and a placeholder decodes none.
- The app asks WidgetKit to reload only once a Tapp widget has been drawn on this install, which makes
  launch cheaper for a player who never added one. A widget added later draws the pre-warmed content on its
  own first request.
- Picture in Picture adapts if a future iOS changes how an app is sent to the background: the window then
  opens over the app instead.
- Editing a stored screen that holds a number JSON cannot represent returns `false`.

### TappLiveActivities

- A pushed start time, anchor or duration that no device can represent — infinite, not a number, or out of
  range — reads as absent.
- A content-state variable nested deeper than 32 levels is skipped; the rest of the state still applies.

## [2.1.0] — 2026-09-27

Adds **home-screen widgets**, and ships the SDK as **three frameworks** instead of one. The second part is a
breaking change inside a minor version, deliberately: 2.0.0 shipped Live Activities only, this is the first
release with a second surface, and splitting now is what keeps a widgets-only app from linking ActivityKit
for ever after. **An app on `from: "2.0.0"` needs the three steps below to build against 2.1.0** — pin
`exact: "2.0.0"` until you are ready.

1. Replace the `TappGo` library with `Tapp`, plus `TappLiveActivities` and/or `TappWidgets`.
2. `import TappGo` → `import Tapp`, and import each surface where you use it.
3. Rename the surface calls — the README's API table maps every one.

### Changed — **breaking: one framework became three**

- **One framework became three.** `TappGo.xcframework` is now `Tapp` (core), `TappLiveActivities` and
  `TappWidgets`. Add the library for each surface you use; `Tapp` comes with whichever you pick. A
  widgets-only app no longer links ActivityKit, and a Live Activities-only app no longer links WidgetKit or
  App Intents.
- **The calls that belong to a surface moved onto it.** `Tapp.startLiveActivity` → `TappLiveActivities.start`,
  `Tapp.configureWidget` → `TappWidgets.configureExtension`, and so on — the README's API table maps every
  one. `Tapp.configure`, `Tapp.setUserID`, `Tapp.logout` and `Tapp.handleURL` are unchanged.
- **Each surface configures itself**, in either order with `Tapp.configure`. `TappAppConfiguration` lost its
  `liveActivities` field; `TappLiveActivities.configure(_:)` takes that configuration instead, because the
  core framework cannot name a type from a framework you may not have linked.
- **Picture in Picture ships in `TappWidgets`.** Its restore tap parks a deep link in the same inbox a
  widget tap uses, which is the one seam the two share.
- **Nothing changed for React Native, Cordova, Unity or Flutter hosts** beyond the version pin: the bridge
  ships inside `Tapp` and its JSON payloads are identical, including `configure`'s. Insulating wrappers from
  exactly this is what the bridge is for. One new failure code, `surfaceNotLinked`, answers a call belonging
  to a framework the app did not add.


### Widgets

- Render a server-configured widget from a native widget extension — `TappWidgets.configureExtension(_:)`
  with a `TappWidgetConfiguration`, then embed `TappSmallWidget()` / `TappMediumWidget()` in your `WidgetBundle`.
  The campaign, its screens, its artwork, and its rules come from the Tapp back office.
- **Interactive.** A tap runs the campaign's own logic on device — scratch, spin, reveal, advance a
  streak — and redraws, with no round trip through your app. Declaring `TappWidgetIntentsPackage` in an
  `AppIntentsPackage` is the whole host-side setup; there are no intent types to write.
- **Pre-warming from the app.** `TappAppConfiguration` takes a trailing `widgetIDs:` parameter naming the
  widgets this app hosts; `configure` fetches their configuration and artwork into the shared cache in the
  background, so the first render is real content instead of a placeholder. It is additive — a widget whose
  cache is cold still fetches on its own when it renders.
- One extension serves up to eight widgets, one per slot — `TappWidgetConfiguration(widgetIDs:appGroupIdentifier:)`
  with `TappWidgets.all`, or `TappSmallWidget(slot:)` / `TappMediumWidget(slot:)` — and several extensions may
  share one App Group. Content and assets are cached there encrypted at rest, as Live Activity content already
  was.
- A widget action that both advances the campaign and opens a deep link now does both.

### Improved

- Widget designs place their elements exactly as authored. Live Activity rendering is unchanged, and no
  configuration change is needed on your side.

### Cross-platform (React Native, Cordova, Unity, Flutter)

- **The bridge covers widgets and Picture in Picture.** `TappBridge` grows eight members —
  `showNextWidgetEntry`, `moveToWidgetEntry`, `setWidgetCountdownDuration`, `setWidgetText`,
  `isWidgetInstalled`, `pendingWidgetLink`, `startPictureInPicture` and `stopPictureInPicture` — so a
  non-native host can drive a campaign, not just start a Live Activity. Same JSON-in, JSON-out envelope as
  the existing members, and additive: nothing already there changed.
- Five of them answer an object-wrapped `Bool` — `{"changed":…}`, `{"applied":…}`, `{"installed":…}`. In
  every case **`false` is a success** meaning nothing happened and there is nothing to undo; an id naming a
  widget, screen or node that does not exist comes back as an `invalidConfiguration` failure instead. Do not
  surface a `false` as an error.
- `pendingWidgetLink` **omits** its `link` key when nothing is waiting, rather than sending `null`, and
  never returns a failure. Reading it consumes the link.
- `isWidgetInstalled` accepts `{}` for the common single-widget case.
- Picture in Picture adds four error codes to the contract: `pictureInPictureUnsupported`,
  `pictureInPictureBackgroundAudioMissing`, `pictureInPictureVideoUnavailable`,
  `pictureInPictureStartFailed`. **Two things to know before you ship it:** starting a presentation sends
  the host app to the background using a **private API**, which App Review may reject *your* bundle over;
  and your app target's `Info.plist` must list `audio` under `UIBackgroundModes` or the call refuses.

### Public API

New, in `TappWidgets`: `TappWidgets.configureExtension(_:)`, `TappWidgetConfiguration`, `TappSmallWidget`,
`TappMediumWidget`, `TappWidgetIntentsPackage`, `TappPictureInPictureConfiguration`. New in `Tapp`:
`TappAppConfiguration.widgetIDs` (a trailing, defaulted initializer parameter). Moved from `Tapp` to
`TappLiveActivities`: every Live Activity call and type — see "Changed" above and the README's table.
Printing a public value shows what it holds, spelled by the SDK rather than by Swift's runtime: `print(error)`
reads `liveActivityAlreadyRunning: A Live Activity with id "wheel" is already showing…` where 2.0.0 printed
`liveActivityAlreadyRunning(id: "wheel")`, and a `TappLiveActivityState` prints its raw value, `active`.

## [2.0.0] — 2026-08-19

The first public release. TappGo renders remote, server-configured content on Apple's Live Activities:
the campaign, its screens, its artwork, and its countdowns are configured in the Tapp back office and
delivered to the device, so changing what a card shows does not require a new app build.

### Live Activities

- Start, update, and end activities from the host app — `Tapp.startLiveActivity(id:entryID:seconds:)`,
  `Tapp.updateLiveActivity(id:entryID:seconds:)`, `Tapp.endLiveActivity(id:entryID:seconds:)`. Each call
  addresses a card by the `id` it was started with and the screen by its `entryID`, both from the
  server-side configuration; the app never assembles, holds, or passes content.
- **Push-to-start and per-activity push updates.** The SDK registers the device's push-to-start token and
  each activity's update token, so a campaign can raise and update a card while the app is closed.
- `seconds` drives every countdown in the design. On `start` and `update` it is a duration for the card's
  clock; on `end` it is a dismissal delay that only says how long the finished card lingers.
- Content the device has cached renders immediately, and a running activity is brought onto newer content
  as it arrives — a countdown resumes rather than restarting.
- Frame-animation fonts, bundled in your extension and registered by the SDK.
- Content and assets are cached in the App Group, encrypted at rest, and shared with your extension.

### Identity and analytics

- `Tapp.setUserID(_:)` and `Tapp.logout()`.
- `Tapp.activeLiveActivities()` — what the system currently has up for your app.
- `Tapp.handleURL(_:)` — hand it every URL your app opens and taps on Tapp cards are attributed.
- Product analytics are reported for you; there is no tracking API to call.

### Public API

`Tapp.configure(_:)`, `Tapp.configureLiveActivity(appGroupIdentifier:)`, `Tapp.setUserID(_:)`,
`Tapp.logout()`, `Tapp.startLiveActivity(id:entryID:seconds:)`,
`Tapp.updateLiveActivity(id:entryID:seconds:)`, `Tapp.endLiveActivity(id:entryID:seconds:)`,
`Tapp.activeLiveActivities()`, `Tapp.handleURL(_:)`, `TappLiveActivity`, `TappAppConfiguration`,
`TappLiveActivityConfiguration`, `TappLiveActivityInfo`, `TappError` — plus a flat Obj-C/JSON bridge
facade used by the React Native, Cordova, Unity, and Flutter wrappers.

### Distribution

- A single signed `TappGo.xcframework` (device and simulator), consumed via Swift Package Manager.
- Ships an Apple privacy manifest declaring the SDK's data collection and required-reason API use, so your
  app's privacy report accounts for it without you describing the binary on its behalf.
- The device dSYM is embedded, so Tapp frames in your crash reports are symbolized.
