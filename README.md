# Voice-to-Action Clash Royale Controller (Android)

Say what you want to play. The phone does it.

> "Drop Valkyrie in the middle, then Fireball the right bridge."

The controller listens on-device, finds Valkyrie and Fireball in your hand, checks the elixir bar, waits until you can afford each card (or drops it, your choice), taps the exact arena position, and shows a small overlay with what it heard, what it played, and how fast.

This is an Android library module (`:clashcontroller`) plus a ready-to-install host app (`:app`). It was built to be merged into the **E.D.I.T.H AI** app (`com.webapp.edithai`), but it also runs on its own.

---

## Read this first

**No rebuilt Edith APK is included.** The APK you sent is a wrapper around an encrypted web bundle with obfuscated native code, and there is no source for it here. A new APK needs your Edith Android project and the Android SDK, and re-signing the existing APK with a different key would stop it from updating over the installed one. So this project ships as source that you add to your Edith project (section "Merging into Edith"), or builds as its own app today.

**Verified in the build environment:** 64 JVM unit tests (command parsing, card fuzzy matching, elixir model, geometry, vision, assembler, command queue). The Android classes were type-checked against hand-written SDK stubs only.

**Not verified:** anything on a real phone. This has never run on a device. Expect to tune: calibration, the elixir bar colour thresholds, card template matching, and whether Clash Royale accepts the injected drag gesture on your phone. Vosk was also not tested with card names; section "Voice engines" explains the fallback.

**Rules and risk.**
- Supercell's terms restrict automation and third-party tools. This controller only acts on spoken commands (a person decides every play), but Supercell can still treat accessibility-driven input as a violation. **Use a secondary account until you know how it behaves.** The risk is on your account.
- Google Play restricts how apps may use the AccessibilityService API. An app that does this and is published on Play needs a clear accessibility-use declaration and prominent in-app disclosure. For personal use, sideloading avoids the review, not the responsibility.
- The service is limited to `com.supercell.clashroyale` in its config, ignores all accessibility events, and never reads other apps.

---

## What it does

| Part | How |
|---|---|
| Voice | Vosk offline streaming recogniser (bundle a ~40 MB model) with the Android `SpeechRecognizer` as fallback. Acts on partial results, so it reacts before you finish the sentence. |
| Understanding | Fuzzy card matching biased toward your 8-card deck (so "valkery" and "fire ball" work), 124 cards built in. Targets: left/right/middle, bridge, tower, king, lane, pocket, river, behind/front, enemy/your. |
| Hand | Reads the 4 slots and the next card from screenshots using templates you teach it once (no card art is bundled). |
| Elixir | Reads the bar, then dead-reckons between frames and follows 1x/2x/3x elixir. |
| Taps | `AccessibilityService.dispatchGesture`: a 130 ms drag from the card to the tile, or tap-card-then-tap-tile. |
| Overlay | Non-touchable HUD: last heard text, last action with reaction time, elixir, hand (unaffordable cards greyed). |

Typical on-device cost is the screenshot cadence (about 360 ms per frame), not computation: parsing a sentence takes about 0.6 ms and one vision pass about 0.2 ms on a laptop JVM. Real phones will be slower than that; those numbers are not phone measurements.

---

## Requirements

- Android 7.0+ (minSdk 24), Android 11+ (API 30) for reading the hand and elixir. On Android 10 and older it still works with slot commands: "slot two right bridge".
- Clash Royale installed on the phone.
- JDK 17 and the Android SDK, plus either Android Studio Meerkat (2024.3.1) or newer, or the included Gradle wrapper (8.11.1).

---

## Build and install the standalone app

```bash
# 1. Offline voice model (optional but recommended; about 40 MB)
tools/fetch_vosk_model.sh

# 2. Build
./gradlew :app:assembleDebug        # or open the folder in Android Studio

# 3. Install
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

If you skip step 1 the controller uses the Android recogniser, which works with no setup but has a short deaf gap after each phrase.

## First-time setup (about 3 minutes)

1. **Open "Clash Voice Controller"** and grant the microphone permission.
2. **Turn on the accessibility service** (button on the setup screen). Android will show its restricted-settings warning for sideloaded apps; on Android 13+ you may first need App info -> three dots -> *Allow restricted settings*.
3. **Enter your 8-card deck**, comma separated, then Save. It shows what it recognised and flags names it didn't.
4. **Calibrate.** The screen switches to Clash Royale and, during a match or the training camp, shows draggable handles. Drag them onto: the two bridge markers (`BRIDGE-L`, `BRIDGE-R`), the four hand slots (`1`-`4`), the next-card box (`NEXT`) and the two ends of the elixir bar (`E-L`, `E-R`). `Taller` / `Shorter` adjust the tile grid's aspect so the drawn tiles line up with the arena. Save. The layout is stored with the screen size; if you change display size the saved layout no longer matches, so calibrate again.
5. **Teach it your cards.** Start a match, then say `learn hand hog rider musketeer fireball zap` (the four cards currently in slots 1-4, left to right). After that the controller identifies slots by elimination against your deck and enrols the rest by itself as cards cycle in.
6. **Start the controller.** A notification with a Stop button stays up while the mic is on.

## Voice commands

| Say | Does |
|---|---|
| `drop valkyrie in the middle` | Plays Valkyrie at the centre of your side |
| `fireball the right bridge` | Spells default to the enemy side; the bridge tile is aimed at |
| `valkyrie middle then fireball right bridge` | Queued in order, each waiting for elixir |
| `slot two left lane` / `first card behind the king` | By hand position |
| `musketeer behind their left tower` | Side and depth words are understood |
| `cancel` / `never mind` | Clears the queue |
| `pause` / `resume` | Mutes and unmutes actions |
| `again` | Repeats the last play |
| `double elixir` / `triple elixir` / `single elixir` | Sets the elixir rate if it gets out of sync |
| `learn hand ...` | Teaches slot templates (4 cards, left to right) |

Troops are clamped to your half of the arena; spells can go anywhere. Miner and Goblin Drill can go anywhere too.

Settings you may want to change: tap mode (drag vs tap-tap), what to do when you can't afford a card ("Wait for it (up to 3.5 s)", "Refuse", or "Tap anyway"), whether to react to partial speech or finished sentences only, the voice engine, and the deck. The setup screen also has a **dry-run box**: type a sentence and it tells you what it would play without touching the screen. Use it to learn the vocabulary.

---

## Merging into Edith

You need the Edith **source** Android project (the Capacitor/Android Studio project the APK was built from).

1. **Copy the module.** Copy `clashcontroller/` into the Edith project root and add to `settings.gradle(.kts)`:
   ```kotlin
   include(":clashcontroller")
   ```
2. **Depend on it** in the Edith app module (`app/build.gradle(.kts)`):
   ```kotlin
   implementation(project(":clashcontroller"))
   ```
   The module's manifest merges in automatically: permissions, the setup activity, the voice service and the accessibility service. Keep Edith's `minSdk 24` or higher. If Edith uses a different Kotlin or AGP version, copy the `kotlin`/`compileOptions` blocks from `clashcontroller/build.gradle.kts` and adjust.
3. **R8 / ProGuard.** `consumer-rules.pro` is applied automatically. If you shrink resources, keep `res/xml/clash_accessibility_service.xml`.
4. **Add a way in.** Either:
   - **From the web UI** (Capacitor): copy `integration/capacitor/ClashControllerPlugin.kt` into the app, register it with `registerPlugin(ClashControllerPlugin::class.java)` in `MainActivity` before `super.onCreate()`, and call `Clash.openSetup()` / `Clash.start()` from your JS. The file header lists every method and event. *This plugin was only type-checked against stand-in classes, not a real Capacitor build.*
   - **From a native entry point**: start `ClashControllerActivity` with an `Intent`.
5. **One microphone at a time.** The controller and Edith's own voice assistant cannot record at once. The controller broadcasts `ClashRuntime.ACTION_ARMED` and `ACTION_DISARMED` inside the app; pause Edith's recogniser between them.
6. **Vosk model.** Run `tools/fetch_vosk_model.sh` before building, or leave it out and use the Android recogniser. The model adds about 40 MB to the APK; use an app bundle or a separate download if size matters.
7. **Store listing.** If you publish on Google Play, declare the AccessibilityService use and show the in-app disclosure before sending users to the accessibility settings (see the policy note above).

Edith's own ads (AdMob, Unity) and billing libraries are untouched.

---

## Voice engines

- **Vosk (preferred).** Fully offline, streaming, no restart gaps. The small model has a fixed vocabulary, and card names such as "Valkyrie" or "Mega Knight" may not be in it. Words it does not know come out as similar-sounding known words, and the matcher is built to tolerate that, but check with the dry-run box and by speaking real commands. If accuracy is poor, try a larger Vosk model or switch the engine to Android.
- **Android recogniser (fallback).** Uses the on-device model on Android 12+, with your deck names passed as biasing hints on Android 13+. Each phrase ends with a brief pause while it restarts.

Choose in the setup screen: Auto (Vosk if bundled), Vosk, or Android.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Taps land in the wrong place | Redo calibration, especially the two bridge markers |
| "Can't read the bar" or elixir stuck at 0 | Calibrate the bar ends; the bar colour thresholds are untested on real devices (`vision/ElixirReader.kt`, `ElixirProfile`) |
| Hand slots show `?` | Run `learn hand ...` again with the cards actually in your slots |
| Nothing is tapped but the HUD shows the command | Clash Royale may be ignoring injected gestures; try tap-tap mode |
| Commands arrive late or are missed | The Android recogniser restarts between phrases; bundle the Vosk model |
| Service turns itself off | Battery optimisation or Android's restricted settings; re-enable it in Accessibility |

## Editing cards and costs

`tools/gen_cards.py` regenerates `core/CardData.kt` from a table (name, elixir, type). Costs and any card Supercell adds or changes can be edited there, or override a cost at runtime with `CardCatalog(cards, costOverrides)`. The roster was compiled from public sources and is not verified against the live game; Goblin Hut and Barbarian Launcher entries conflicted between sources.

## Project layout

```
clashcontroller/                  Android library
  core/      pure Kotlin: matcher, parser, brain, geometry, elixir (unit-tested)
  vision/    pure Kotlin: hand + elixir readers (unit-tested)
  service/   Accessibility, voice foreground service, speech engines, settings
  ui/        setup screen, calibration overlay, HUD
app/                              standalone host app
integration/capacitor/            optional bridge for the Edith web UI
tools/                            gen_cards.py, fetch_vosk_model.sh
```

Run the unit tests with `./gradlew :clashcontroller:testDebugUnitTest`.
