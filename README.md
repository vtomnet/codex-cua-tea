poking around a bit in codex's new computer use functionality. see <https://openai.com/index/codex-for-almost-everything/>
Codex App Version 26.415.20818 (1727)
macOS Tahoe 26.3.1 (a)
2026-04-16

<https://x.com/vtomnet/status/2044871559329018155>

`/Applications/Codex.app/Contents/Resources/plugins/openai-bundled/plugins/computer-use/Codex Computer Use.app/Contents/Resources/Package_ComputerUseClient.bundle/Contents/Resources/AppInstructions` holds markdown docs for interacting with Notion, Spotify, etc. Copied to /AppInstructions/ in this repo.

Various references to "Sky" within Codex Computer Use.app. c.f. <https://openai.com/index/openai-acquires-software-applications-incorporated/>.

```bash
/Applications/Codex.app % fd sky
Contents/Resources/plugins/openai-bundled/plugins/computer-use/Codex Computer Use.app/Contents/MacOS/SkyComputerUseService
Contents/Resources/plugins/openai-bundled/plugins/computer-use/Codex Computer Use.app/Contents/SharedSupport/SkyComputerUseClient.app/
Contents/Resources/plugins/openai-bundled/plugins/computer-use/Codex Computer Use.app/Contents/SharedSupport/SkyComputerUseClient.app/Contents/MacOS/SkyComputerUseClient
Contents/Resources/plugins/openai-bundled/plugins/computer-use/Codex Computer Use.app/Contents/SharedSupport/SkyComputerUseClient.app/Contents/Resources/SkyComputerUseClient_Parent.coderequirement
```

`/Applications/Codex.app/Contents/Resources/plugins/openai-bundled/plugins` contains two more plugins besides computer-use: browser-use, and chrome.

```bash
openai-bundled/plugins % tree chrome
chrome
├── scripts
│   ├── browser-client.mjs
│   ├── check-extension-installed.js
│   ├── chrome-extension-installer.js
│   ├── install-remote-extension.js
│   ├── installed-browsers.js
│   └── installManifest.mjs
└── skills
    ├── browser-use-install
    │   └── SKILL.md
    └── chrome
        └── SKILL.md

5 directories, 8 files
openai-bundled/plugins % tree browser-use
browser-use
├── scripts
│   └── browser-client.mjs
└── skills
    └── browser
        ├── agents
        │   └── openai.yaml
        └── SKILL.md

5 directories, 3 files
```

`plugins__chrome__skills__chrome__SKILL.md` looks like the bulk of the system prompt for browser use. good read

`plugins__browser-use__skills__browser__SKILL.md` is similar. references "@chrome" functionality

---

> I dug through it, and the big architectural finding is that Codex.app does not seem to do Mac computer use directly inside Electron. The Electron app stages a bundled `computer-use` plugin under `~/.codex/.tmp/bundled-marketplaces/openai-bundled/plugins/computer-use`, and `/Users/tm/.codex/.tmp/bundled-marketplaces/openai-bundled/plugins/computer-use/.codex-plugin/plugin.json:1` plus `/Users/tm/.codex/.tmp/bundled-marketplaces/openai-bundled/plugins/computer-use/.mcp.json:1` show that Codex launches a separate helper, `SkyComputerUseClient`, in `mcp` mode.
> 
> That helper lives inside a standalone app bundle, `Codex Computer Use.app`, with bundle id `com.openai.sky.CUAService`, version `1.0.750`, and `LSUIElement=true`, so it’s meant to run as a background UI-less app. `/Users/tm/.codex/.tmp/bundled-marketplaces/openai-bundled/plugins/computer-use/Codex Computer Use.app/Contents/Info.plist:1` also shows it auto-updates independently of Codex via Sparkle. The nested client app has parent-launch constraints, so OpenAI clearly expects this to be a parent/service + child/client setup, not “just a binary”.
> 
> The implementation looks exactly like “more than pure pixels”. In the binaries I found direct imports for Accessibility APIs: `AXUIElementCreateSystemWide`, `AXUIElementCreateApplication`, `AXUIElementCopyElementAtPosition`, `AXUIElementCopyMultipleAttributeValues`, `AXUIElementPerformAction`, `AXUIElementSetAttributeValue`, `AXObserverCreateWithInfoCallback`, and friends. I also found screenshot/window APIs: `SCScreenshotManager`, `SCShareableContent`, `SCStreamConfiguration`, and `CGWindowList*`. So the stack is very likely: capture a target window screenshot, walk the AX tree, and then act on semantic elements when possible instead of blindly clicking pixels.
> 
> There’s even richer evidence that they’re extracting structure, not just labels. The binaries contain `AXAttributedStringForTextMarkerRange`, `AXAttributedStringMarkdownWriter`, `retrieveAttributedTextFromTextAreas`, and `retrieveAttributedTextFromWebAreas`. That strongly suggests they’re pulling text out of text/web accessibility ranges and normalizing it, probably to give the model better-than-OCR context.
> 
> The exposed tool surface confirms the shape of the system. The MCP strings list `list_apps`, `get_app_state`, `click`, `perform_secondary_action`, `scroll`, `drag`, `type_text`, `press_key`, and `set_value`. The bundled descriptions say `get_app_state` returns the app’s key-window screenshot plus accessibility tree, and they explicitly tell the model to prefer element-targeted interactions by AX-tree index over coordinate clicks. That’s basically Ari’s quote in concrete form. `list_apps` is also richer than I expected: its description says it returns running apps plus apps used in the last 14 days, with usage frequency.
> 
> It also really is built for background operation. The tool instructions literally say Computer Use can work while the user continues using other apps, and warn the model not to do disruptive things like clobbering the clipboard. I found session-scoped and persistent approval concepts (`sessionApprovedBundleIdentifiers` vs `approvedBundleIdentifiers`), explicit prompt-injection/data-theft warnings in the approval copy, and a feature-flag string about showing backgrounded apps in picture-in-picture. So the “background without disrupting your flow” claim is not just marketing copy; the product text and code shape both point that way.
> 
> On the Electron side, Codex has UI for an always-allowed apps list and computer-use sound settings. The main bundle stores persistent approvals in the app-group container as `~/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Application Support/Software/ComputerUseAppApprovals.json`, and it stores the click sound mode in defaults domain `com.openai.sky.CUAService` under key `computerUseSoundMode`. The options I found are basically foreground clicks only, foreground+background clicks, or off.
> 
> There’s also clearly some extra Mac automation machinery beyond AX + screenshots. The service/client are signed with the Apple Events entitlement, link `ScriptingBridge`, and contain types like `MessagesAppleEventsPermission`, `MailAppleEventsPermission`, `CalendarAppleEventsPermission`, and `OmniFocusAppleEventsPermission`. I also found strings like `Avoid falling back to AppleScript during a computer use session`, which suggests AppleScript/Apple Events exist in the stack, but not as the preferred primary path. My read is that Apple Events are supplemental, while AX + window screenshots are the core.
> 
> One more interesting layer: they ship app-specific instruction files for Notion, Spotify, Apple Music, Numbers, and Clock. So part of the “delight” is not only low-level control, but also per-app operational guidance fed to the model. That’s a very practical way to make computer use look smarter without needing magical APIs.

---

> I dug through the only real payload here, `MacOS/SkyComputerUseService`, which is a stripped Swift Mach-O. The action layer is not one thing; it has two distinct execution paths. The pure Accessibility path is explicit in the imports and callsites: `perform_secondary_action` bridges the action name to `NSString` and calls `AXUIElementPerformAction` directly at `0x1004d1dcc` and `0x1004d1f2c`, and `set_value` calls `AXUIElementSetAttributeValue` at `0x1004cf8a8` / `0x1004cf9bc`. So those two tools are literally AX API calls.
> 
> A normal `click`, though, is not primarily `AXPress`. The click path I found goes through synthetic mouse input. The high-level handler logs strings like “Prepare to interact with element %ld.”, “Move to location (%f, %f) above window %u.”, and “Dispatch click to element %ld.”, then computes the target point from the last `get_app_state` tree/screenshot and converts it through scale/translation transforms into WindowServer coordinates. You can see the coordinate math in the paths around `0x1000465cc…0x100046ef0` and `0x10004e204…0x10004efdc`, where it uses `CGAffineTransformMakeScale`, `CGAffineTransformMakeTranslation`, and `CGPointApplyAffineTransform`. There’s also a cursor/focus prep layer around it: strings and symbols reference `ComputerUseCursor`, `SyntheticAppFocusEnforcer`, `SystemEventObserver`, and `clickEventTap`.
> 
> The actual click event synthesis is in the code around `0x10050a734`. That function calls `[NSEvent mouseEventWithType:location:modifierFlags:timestamp:windowNumber:context:eventNumber:clickCount:pressure:]`, then immediately asks the resulting `NSEvent` for its `.CGEvent`. After that it mutates the `CGEvent` through stripped helper wrappers whose signatures line up with the CoreGraphics setters: one matches `CGEventSetLocation`, one matches `CGEventSetIntegerValueField`, one matches `CGEventSetFlags`, and another later matches `CGEventSetTimestamp`. The replay loop is at `0x100509a84`: it walks an event sequence, compares each event’s scheduled time to `NSProcessInfo.systemUptime`, sleeps if needed, stamps the event, and posts it through another dynamically resolved WindowServer/CGEvent posting function. The exact symbol names are hidden behind obfuscated `swift_once` initializers, but the call shapes are consistent with `CGEventCreateMouseEvent` / `CGEventPost`-style APIs, and the binary also contains the telltale strings `WindowServerSPI` and `Prefer simulating physical clicks over Accessibility actions.`
> 
> So the short version is: `click` is real input injection, not just AX activation. `perform_secondary_action` is AX. `set_value` is AX. Keyboard actions appear to use the same synthetic-input family as click — there’s a separate path using `otherEventWithType:...subtype:data1:data2:` plus `.CGEvent`, and the binary has `keyboardEventTap` right next to `clickEventTap`. Menu items are special-cased: there are explicit strings for “Mouse action not supported for menu items” and “Failed to click menu item”, so those are not treated as ordinary physical clicks.
