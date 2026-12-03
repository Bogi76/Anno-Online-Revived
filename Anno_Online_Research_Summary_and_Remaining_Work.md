# Anno Online Server Emulator / Revival {#anno-online-server-emulator--revival}

## Research summary and remaining work

**Last updated:** 3 December 2026\
**Project status:** Website routing and launcher integration are
partially reconstructed. The original game client, game bootstrap,
authentication handoff, server endpoints, and gameplay protocol remain
unrecovered.

------------------------------------------------------------------------

## 1. Project goal {#1-project-goal}

Reconstruct enough of the original Anno Online infrastructure to run a
compatible revival/emulator. The investigation has focused on
recovering:

1.  The original website and game-launch flow.
2.  The standalone Uplay and Steam launchers.
3.  Authentication and token handoff.
4.  The actual game client and its assets.
5.  The game-server endpoints and network protocol.
6.  The server-side behavior needed to support a playable emulator.

A key distinction throughout this work is between **confirmed
evidence**, **reasonable inference**, and **unknowns**. A recovered
route, parameter name, or launcher callback does not by itself establish
the complete protocol or prove that a server-side operation still works.

------------------------------------------------------------------------

## 2. High-level status {#2-high-level-status}

  Area                                  Status                                        What is known
  ------------------------------------- --------------------------------------------- ---------------------------------------------------------------------------------------------------
  Steam distribution                    Partially recovered                           Steam App ID, depot IDs, Windows manifest, and launcher contents identified
  Standalone Uplay launcher             Recovered locally                             NW.js wrapper, launch URL construction, language handling, and iframe bridge identified
  Steam launcher                        Recovered locally                             NW.js wrapper, Steam identity/token parameters, overlay integration, and iframe bridge identified
  Website login and launch JavaScript   Partially recovered                           Login, token-request, redirect, JSONP/CORS request patterns identified
  Website routes                        Partially recovered                           Several API routes and `/en/play` route identified; normal API responses not recovered
  Website-to-launcher integration       Interface confirmed; implementation missing   Launcher expects website-side `appScripts.php` / `steamScripts.php` integration
  Actual game bootstrap                 Not recovered                                 No confirmed playable game SWF or complete game-loader sequence
  Game assets                           Not recovered                                 Steam depot did not contain the game client or asset packages
  Game server endpoints                 Not recovered                                 No confirmed gameplay endpoint or service contract
  Gameplay protocol                     Not recovered                                 No validated message format, session flow, or server state model
  Emulator implementation               Not ready for gameplay                        Launcher/web groundwork exists, but core client/server behavior is still unknown

------------------------------------------------------------------------

## 3. Steam launcher findings {#3-steam-launcher-findings}

### Distribution identifiers

-   Steam App ID: `336510`
-   Windows depot: `336511`
-   Linux depot: `336512`
-   macOS depot: `336513`
-   Recovered Windows depot manifest: `8216434515660113903`
-   Manifest build: `797195`
-   Manifest date: `2015-10-01`

The recovered Windows depot archive was 91,906,255 bytes and contained
137 entries.

**Archive SHA-256:**

`0dd6cd18fe95d8d67dded57d8921a1a6891dde2ace183c405beb25d7dc9827bc`

### Launcher architecture

The Steam release uses an NW.js desktop wrapper with:

-   Greenworks / Steam integration.
-   `steam_api.dll` and `greenworks-win32.node`.
-   Localization and launcher UI assets.
-   A website embedded in an iframe.
-   A local security token stored in `savegame.dat`.
-   A campaign identifier passed to the website.

The launcher is not the game client itself. The recovered depot
contained no confirmed game SWF or local game asset packages.

### Steam iframe URL

The launcher constructs its iframe URL using the selected language\'s
entry in `availableLanguages` and appends:

``` text
?steam_id=<Steam account ID>
&steam_token=<security token>
&pid=ANO_WW_02_0175_02_119_22_0415_00
&cid=
&utm_source=0175
&utm_campaign=ANO_WW_02_0175_02_119_22_0415_00
&utm_medium=contentintegration
```

The actual language-to-URL mappings still need to be extracted from
`js/languages.js`.

### Steam launcher bridge

When the iframe loads, the launcher writes functions directly into the
child window:

-   `steamSetLanguage`
-   `openExternalBrowser`
-   `setGameLayerState`
-   `openShopInOverlay`
-   `triggerApplicationRestart`

The launcher also sends messages to the iframe using `postMessage`,
including:

-   `closeGameLayer`
-   `showAbout`
-   `resetShop`

This is a two-way integration, but it is **not exclusively a
`postMessage` protocol**. Some child-to-parent calls are direct
JavaScript functions injected into `contentWindow`.

The launcher comments explicitly say that `setGameLayerState`,
`steamSetLanguage`, and `openExternalBrowser` are called from
`steamScripts.php`.

### Steam overlay and token details

-   The launcher listens for Steam overlay activation.
-   If the overlay is unavailable when the shop is requested, it falls
    back to opening a shop iframe.
-   The local token can be regenerated as a lowercase alphanumeric
    string of the configured length.
-   Regenerating or storing a local token does not prove that the
    original server accepts it or explain how it is validated.

Known Steam launcher hashes:

  File                      SHA-256
  ------------------------- --------------------------------------------------------------------
  `index.html`              `d79ce8eb5a90a49f3bf03e5c82a3758185b049b7b06e93adb6ca90432e5a5b7e`
  `package.json`            `cd7fb558f12bb97317e5ddb7f2b51ccf3d9685976355aebd77dec6d215dac7a8`
  `languages_defaults.js`   `292bdf37a1ad49b703f24f1ef02d1f5979a05d467fe7f8e37a660b9a4c083497`
  `greenworks-win32.node`   `106a36330eed0b9056d8b4a00449299231bd3bf0afe5b6185ec29ce956d757a2`
  `steam_api.dll`           `0bdba265a140a963464b4fad889d7a8dede05aba8c914ab2e83026255b6a2f41`

------------------------------------------------------------------------

## 4. Standalone Uplay launcher findings {#4-standalone-uplay-launcher-findings}

### Installer and architecture

The standalone launcher is an NW.js application installed locally at:

``` text
D:\AnnoOnlineRevived\AnnoOnline\
```

An archived installer was located at:

`https://web.archive.org/web/20171210111709id_/http://static.cdn.ubi.com/0027/standalone/v1/bluebyte/Anno%20Online%20Installer.exe`

The launcher uses an embedded website iframe and does not contain the
game client locally.

Its `package.json` reports build date:

`2015-12-15 17:24:16`

It enables legacy plugin-related Chromium switches, and its Flash
detection code checks for PPAPI Flash or Adobe Flash through SWFObject.
The launcher expects at least Flash `6.0.65` in that detection path. No
bundled Pepper Flash runtime was found. The presence of plugin switches
is not evidence that a working Flash runtime is installed.

**Safety note:** Flash is end-of-life. Do not install an old Flash
runtime into a normal daily-use environment. If testing requires it, use
a disposable, isolated virtual machine.

### Uplay iframe URL

The launcher constructs its iframe URL from
`availableLanguages[gameLanguage]` and appends:

``` text
?pseudo_standaloneuplay=1
&pid=ANO_WW_00_1000_10_500_55_1115_00
&cid=
&utm_source=0175
&utm_campaign=ANO_WW_00_1000_10_500_55_1115_00
&utm_medium=contentintegration
```

The actual language-to-URL mappings still need to be extracted from
`js/languages.js`.

### Uplay launcher bridge

When the iframe loads, the launcher injects these functions into its
child window:

-   `appSetLanguage`
-   `appLogout`
-   `openExternalBrowser`
-   `setGameLayerState`
-   `triggerApplicationRestart`

The launcher sends `postMessage` commands such as `closeGameLayer` and
`showAbout` to the iframe.

The launcher comments explicitly state that `setGameLayerState`,
`appSetLanguage`, and `openExternalBrowser` are called from
`appScripts.php`.

### Uplay updater

`update.html` loads a remote `appVersion.js` endpoint from
`de.anno-online.com`. The JSONP callback expects:

-   `payload.anno.bluebyte.version`
-   `payload.anno.bluebyte.url`

If the version is null, the updater starts the application. The
updater\'s full historical behavior and endpoint response remain to be
reconstructed.

------------------------------------------------------------------------

## 5. Website login and launch findings {#5-website-login-and-launch-findings}

### Recovered website API routes

The following routes were identified in the archived website JavaScript:

``` text
/en-GB/api/user
/en-GB/api/user/token
/en-GB/api/user/profile/repeatdoi
/en/api/user/login
/en-GB/api/user/login
```

The existence of these routes is confirmed by client references. Their
full server-side contracts are not known.

### Archived API responses

Five retrieved API response bodies were identical generic error
responses:

``` json
{
  "status": "EXCEPTION",
  "data": {
    "overlay": {
      "title": "Error",
      "text": "A general error has occurred. Please refresh the page and try again."
    }
  }
}
```

Each body was 142 bytes and had SHA-256:

`5A9857ED622A8A999BBD89357E60D114BF938F7E46B9A2B421CA9A1FB03C6FDB`

These responses confirm neither successful authentication nor the normal
response schema.

### Login and launch behavior in `built.js` {#login-and-launch-behavior-in-builtjs}

The recovered `built.js` contains:

-   `LoginCommon` for login UI and form handling.
-   `gm_RegisterForm` for registration flow.
-   `GameLink` / `PlayNowLink` for game-launch handling.
-   `gm_Request` for JSONP requests.
-   `gm_CORSRequest` for CORS-enabled JSON requests.

Important observed behavior:

-   Login fields include `name` and `password`.
-   The login UI handles remember-me, CAPTCHA, password updates, and
    language redirects.
-   `PlayNowLink` checks the Flash version.
-   If `dsoAuthToken` is absent, it requests
    `/<languagePath>/api/user/token`.
-   It then opens `playNowforwardUrl`.
-   Registration logic uses response fields including `url`, `step`,
    `userCountry`, `pid`, `cid`, and `user`.

The request helper:

-   Forces HTTPS port 443.
-   Removes a trailing slash from request URLs.
-   Adds `requestCode=window.reqPay`.
-   Adds an `origin` query parameter when present.
-   Uses JSONP with a 15-second timeout.
-   Uses `jsonp_key` cookie and configurable callback / HTTP-method
    parameter names.

The exact request/response behavior must be recovered from server
evidence or controlled reproduction; the JavaScript alone does not
reveal all backend semantics.

### Historical site configuration

A 2017 homepage configuration included:

-   `jsonpSecureKeyCookieName='jsonp_key'`
-   `jsonpParameter={callback:'jsoncallback',httpmethod:'httpmethod'}`
-   `playNowforwardUrl="http://en.anno-online.com/en/play"`
-   `gameserverUrl='http://en.anno-online.com/en/play'`
-   `languagePath='en-GB'`
-   `cookieDomain='en.anno-online.com'`
-   `requiredFlashVersion='11.4'`
-   `apiHost='en.anno-online.com'`
-   `fastApiHost='en.anno-online.com'`

A January 2018 homepage configuration included:

-   `playNowforwardUrl='/en/play'`
-   `gameserverUrl='/en/play'`
-   `languagePath='en-GB'`
-   `requiredFlashVersion='11.4'`
-   `apiHost='en.anno-online.com'`

The JSONP secure key and `reqPay` values varied by capture and should be
treated as capture-specific values, not permanent credentials.

### `/en/play` route

The route had 84 historical captures in the investigated index. The only
HTTP 200 result found was a 2013 promotional teaser, not the actual
game. A 2017 request redirected to `/en-GB` and set
language/session-related cookies.

Conclusion: `/en/play` is confirmed as a launch/routing entry point, but
it is **not confirmed as the actual game bootstrap**.

------------------------------------------------------------------------

## 6. Archived website JavaScript and SPA findings {#6-archived-website-javascript-and-spa-findings}

### Common scripts recovered

January 2018 captures were found for:

  Script                        Capture timestamp CDX digest                             CDX length
  --------------------------- ------------------- ------------------------------------ ------------
  `common/gamelink.js`           `20180125102633` `P33AEKRUO2QR7Z3YEWUD3PRZH6AAJGDW`           1760
  `common/game.js`               `20180125102603` `E5D2IKHYS5XVUXYTEUWQXEK4DUU7RY6C`           1022
  `common/LoginRedirect.js`      `20180125102601` `WET7GYZWDLWCDTUO3QB7NT7OK7EFRLJU`           1306
  `common/login.js`              `20180125102616` `33JD47XXNS5R74P6AKA6JLMSMBGUAUBL`           3136
  `common/request.js`            `20180125102631` `T5YNBTJOHPPSKFE6TGSPCCTHDTKEI3WI`           2885

The common `game.js` identifies game families using body CSS classes
(`game_tso`, `game_sho`, `game_ao`, `game_mmho`, `game_pgo`); it does
not reveal the Anno Online game engine.

### SPA scripts

The following 2018 community SPA files were investigated:

``` text
sites/default/themes/anno/js/communitypage/site/spa.js
sites/default/themes/anno/js/communitypage/site/spa/kongregate.js
sites/default/themes/anno/js/communitypage/site/spa/standaloneuplay.js
sites/default/themes/anno/js/communitypage/site/spa/steam.js
```

The SPA code calls functions such as:

-   `openGameLayer()`
-   `appDomReady()`
-   `steamDomReady()`
-   `showExternalLayer()`

However, those definitions were not found in the recovered local
JavaScript set.

The Kongregate integration handles embedding checks and
promotion-related behavior, but does not define `openGameLayer`.

The standalone Uplay and Steam SPA scripts call their respective
DOM-ready functions conditionally but do not define them.

### Other recovered scripts

Ancillary files such as `chromeInlineGameInstaller.js`, `dialog.js`,
`form.js`, and `browserupdate.js` were recovered or inspected. They did
not provide the missing game-layer initialization functions.

Searches across more than 100 local file matches did not find
definitions of:

-   `openGameLayer`
-   `appDomReady`
-   `steamDomReady`
-   `showExternalLayer`
-   `kongregateUrl`

This suggests the definitions may be in dynamically generated scripts,
omitted bundles, or server-generated platform integration code. It is
not proof that they existed only in PHP.

### Wayback CDX length discrepancies

For several 2018 SPA and landing-page scripts, CDX-reported lengths did
not match the actual archived response-body lengths. For example:

-   `spa.js`: CDX length 3091, archived body/header length 10,359.
-   `kongregate.js`: CDX length 1500, archived body/header length 2186.
-   `partner_standaloneuplay.js`: CDX length 1048, downloaded response
    length 1085.
-   `landingpage/steam.js`: CDX length 980, downloaded response length
    902.

Therefore, do not discard a capture solely because its CDX length
differs. Verify the actual archived response and headers.

------------------------------------------------------------------------

## 7. Website archive inventory and earlier searches {#7-website-archive-inventory-and-earlier-searches}

-   The Wayback inventory contains 440 archived URLs: 423 on the English
    host and 17 on the root host.
-   Root-host captures were concentrated around January/February 2018.
-   English-host captures span 2012--2018.
-   The only `.swf` found in the initial host inventory was
    `/teaser/js/NonverBlaster.swf`, captured in 2013, 40,135 bytes. It
    is a promotional player, not the game.
-   Searches of partner routes such as `/en-GB/partner/steam` and
    `/en-GB/partner/uplay` did not yield useful archived pages in the
    investigated queries.
-   Several older missing-JavaScript paths returned Wayback error/HTML
    bodies rather than actual JavaScript. Such files must be checked by
    content type and body, not filename alone.

------------------------------------------------------------------------

## 8. Confirmed architecture so far {#8-confirmed-architecture-so-far}

The evidence supports this broad launch architecture:

``` text
Desktop launcher (NW.js)
    |
    | creates iframe URL using availableLanguages[gameLanguage]
    | adds platform parameters and campaign identifiers
    v
Anno Online website inside iframe
    |
    | login / session / token logic
    | platform-specific integration scripts
    | game-layer initialization
    v
Game-layer / client bootstrap
    |
    | not yet recovered
    v
Actual game client and game services
    |
    | endpoints and protocol not yet recovered
    v
Game server
```

The launcher and website communicate in two ways:

1.  The launcher injects callable JavaScript functions into the
    iframe\'s `contentWindow`, allowing website code to call back into
    the desktop application.
2.  The launcher sends `postMessage` commands into the iframe for
    actions such as closing the game layer or resetting the shop.

The exact point where the website loads the actual game client remains
unknown.

------------------------------------------------------------------------

## 9. Remaining work --- prioritized checklist {#9-remaining-work--prioritized-checklist}

### Priority 1: Finish launcher URL and bridge reconstruction

-   [ ] Extract and archive `AnnoOnline\js\languages.js` from the Uplay
    launcher.
-   [ ] Extract and archive `AnnoOnline2\js\languages.js` from the Steam
    launcher.
-   [ ] Compare both `availableLanguages` maps.
-   [ ] Record the exact iframe URL for every supported
    language/platform.
-   [ ] Search all local `.js`, `.html`, `.htm`, and `.php` files for
    `appScripts.php`, `steamScripts.php`, `appSetLanguage`,
    `steamSetLanguage`, and `setGameLayerState`.
-   [ ] Determine the exact website paths and query parameters used to
    load `appScripts.php` and `steamScripts.php`.
-   [ ] Search Wayback CDX for those exact script URLs and relevant
    query-string variants.
-   [ ] Retrieve the archived PHP-generated JavaScript, if available.
-   [ ] Recover definitions or implementations of `openGameLayer`,
    `appDomReady`, `steamDomReady`, and `showExternalLayer`.

**Why first:** these scripts are explicit launcher dependencies and may
explain the missing platform initialization and game-layer behavior.

### Priority 2: Reconstruct the complete website launch sequence

-   [ ] Obtain complete archived HTML for the Uplay and Steam iframe
    landing pages.
-   [ ] Identify every script loaded by those pages, including
    dynamically generated scripts and scripts with query parameters.
-   [ ] Trace the flow from initial iframe load to login/session
    establishment.
-   [ ] Trace the `dsoAuthToken` lifecycle and the `/api/user/token`
    request.
-   [ ] Determine how the platform parameters (`pseudo_standaloneuplay`,
    `steam_id`, `steam_token`, `pid`, `cid`, `utm_*`) are consumed.
-   [ ] Determine what `/en/play` redirects to under a valid session.
-   [ ] Locate the actual game-layer container and the code that inserts
    or initializes the game client.
-   [ ] Identify whether the website uses a SWF URL, dynamically
    generated embed markup, another iframe, or a separate client
    transport.

### Priority 3: Recover the actual game client and assets

-   [ ] Search all relevant Wayback CDX indexes for game-client file
    extensions and asset package names, not just the initial host
    inventory.
-   [ ] Search archived HTML and JavaScript for `.swf`, `flashvars`,
    `object`, `embed`, `application/x-shockwave-flash`, asset manifests,
    CDN hostnames, and loader class names.
-   [ ] Investigate historical CDN hosts and subdomains referenced by
    the site.
-   [ ] Search for game-client files outside the main website host.
-   [ ] Investigate whether the game client was downloaded after
    authentication or served from a separate CDN.
-   [ ] Check archived network logs, browser cache artifacts, or
    installation remnants if available.
-   [ ] Determine the game client version/build and its dependencies.
-   [ ] Preserve every recovered asset with original URL, capture
    timestamp, response headers, size, and cryptographic hash.

**Important:** the promotional `NonverBlaster.swf` is not the game
client. The Steam depot also did not contain a confirmed game client.

### Priority 4: Recover authentication and session semantics

-   [ ] Find normal successful responses for `/api/user`,
    `/api/user/token`, and login routes.
-   [ ] Determine whether `dsoAuthToken` is a cookie, local/session
    value, response field, or a combination.
-   [ ] Identify token creation, expiry, validation, and refresh
    behavior.
-   [ ] Determine the role of `jsonp_key`, `jsonpSecureKey`,
    `requestCode`, `reqPay`, and `origin`.
-   [ ] Recover login request parameters and successful response
    schemas.
-   [ ] Establish how standalone Uplay and Steam identities are bound to
    website accounts.
-   [ ] Determine whether the Steam `steam_token` is the
    launcher-generated local token, a server-issued token, or a separate
    credential. Do not assume equivalence.
-   [ ] Identify any anti-CSRF, signature, or session-binding
    mechanisms.

### Priority 5: Recover game-server endpoints and protocol

-   [ ] Identify the hostnames and ports used by the actual client.
-   [ ] Determine whether gameplay uses HTTP(S), WebSocket, TCP, UDP, or
    a Flash-specific transport.
-   [ ] Recover initial connection/bootstrap messages.
-   [ ] Recover authentication/session negotiation between client and
    game server.
-   [ ] Identify serialization and compression formats.
-   [ ] Recover message identifiers, request/response schemas, and state
    synchronization behavior.
-   [ ] Identify server-side concepts such as player profile, island,
    buildings, resources, quests, trade, chat, and persistence.
-   [ ] Find archived traffic captures, client logs, source maps, debug
    logs, or protocol strings.
-   [ ] Build a protocol specification from evidence before implementing
    server behavior.

### Priority 6: Emulator design and implementation

-   [ ] Decide whether the revival will run the original client
    unchanged or use a replacement client.
-   [ ] Define a compatibility layer for login, session management, and
    platform identity.
-   [ ] Implement the minimum server handshake and authentication flow.
-   [ ] Implement persistent player/account state.
-   [ ] Add game systems incrementally, based on recovered client
    behavior and protocol evidence.
-   [ ] Create deterministic test fixtures for captured requests and
    responses.
-   [ ] Separate recovered facts from emulator-specific compatibility
    decisions.
-   [ ] Add regression tests for every recovered route, message, and
    state transition.

### Priority 7: Runtime and preservation environment

-   [ ] Set up an isolated legacy runtime for any Flash/NW.js
    compatibility testing.
-   [ ] Record exact Node-Webkit/NW.js and Chromium versions used by the
    launchers.
-   [ ] Preserve original launchers and archives read-only.
-   [ ] Maintain a manifest containing original URLs, Wayback
    timestamps, file sizes, hashes, and retrieval notes.
-   [ ] Avoid exposing legacy Flash or outdated Chromium to the public
    internet.
-   [ ] Document reproducible setup and test procedures.

------------------------------------------------------------------------

## 10. Immediate next actions {#10-immediate-next-actions}

The next work session should focus on these concrete inputs:

1.  Upload both launcher `js/languages.js` files.
2.  Run the local search for `appScripts.php` and `steamScripts.php`
    references and upload `AnnoOnline_Bridge_References.csv`.
3.  Use the recovered language mappings and exact script paths to
    construct targeted Wayback CDX queries.
4.  Retrieve the platform integration scripts before broadening the
    archive search.

Suggested PowerShell search:

``` powershell
$patterns = @(
    'appScripts\.php',
    'steamScripts\.php',
    'appSetLanguage',
    'steamSetLanguage',
    'setGameLayerState'
)

Get-ChildItem -Path . -Recurse -File |
    Where-Object {
        $_.Extension -in '.js', '.html', '.htm', '.php'
    } |
    Select-String -Pattern $patterns |
    Select-Object Path, LineNumber, Line |
    Export-Csv ".\AnnoOnline_Bridge_References.csv" `
        -NoTypeInformation -Encoding UTF8
```

------------------------------------------------------------------------

## 11. Evidence handling and working rules {#11-evidence-handling-and-working-rules}

-   Preserve original files; analyze copies.
-   Record source URL, Wayback timestamp, HTTP status, MIME type,
    response length, and SHA-256 for recovered files.
-   Do not treat CDX length as definitive when the archived response
    body/header gives a different length.
-   Verify that a retrieved `.js` file is actually JavaScript; Wayback
    error pages can masquerade as missing script downloads.
-   Treat values such as JSONP secure keys and `reqPay` as
    capture-specific unless proven otherwise.
-   Distinguish launcher-local tokens from server-issued authentication
    tokens.
-   Do not infer that `/en/play` is the game server merely because the
    site calls it `gameserverUrl`.
-   Do not infer that a launcher bridge callback reveals the game
    protocol.
-   Avoid spending time on duplicate homepage bundles unless they
    contain a dependency needed by the launch chain.

------------------------------------------------------------------------

## 12. Bottom line {#12-bottom-line}

The project has made meaningful progress on the **outer launch
infrastructure**:

-   The Steam and standalone Uplay launchers are understood at the
    structural level.
-   Their iframe parameters and two-way launcher bridge are confirmed.
-   The website\'s login/token/launch JavaScript and several historical
    API routes are identified.
-   The missing platform integration scripts are now a concrete,
    high-priority target.

However, the central requirements for a playable revival are still
outstanding: the actual game client/bootstrap, successful authentication
semantics, game-server endpoints, and gameplay protocol. The immediate
objective is to recover the platform integration scripts and trace the
iframe launch chain all the way to the real client.
