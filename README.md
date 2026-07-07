# Jog Assistant

A React Native (Expo) interval-jogging app: live GPS distance tracking, alternating
jog/rest beeps, progressive-overload prompts, and a full session history with route
maps and trend charts.

---

## 1. Architecture

```
JogAssistant/
├── App.js                        # navigation stack + providers, entry point
├── app.json                      # Expo config (permissions, plugins)
├── package.json
├── babel.config.js
├── scripts/
│   └── generate_sounds.py        # regenerates the 3 beep/chime WAV files
├── assets/sounds/
│   ├── jog_beep.wav               # 880 Hz, plays on JOG phase start
│   ├── rest_beep.wav              # 440 Hz, plays on REST phase start
│   └── finish_chime.wav           # 3-note chime, plays on session finish
└── src/
    ├── context/
    │   └── SessionContext.js     # global state: pending run settings + last-used settings
    ├── hooks/
    │   ├── useGPSTracking.js     # wraps expo-location, outputs distance + polyline
    │   └── useIntervalTimer.js   # drives the jog/rest phase cycle
    ├── services/
    │   ├── geoService.js         # Haversine distance math
    │   ├── permissions.js        # location permission helper
    │   ├── audioService.js       # loads/plays the 3 cue sounds (expo-audio)
    │   └── storageService.js     # AsyncStorage-backed session log + last settings
    ├── components/
    │   ├── NumberStepperInput.js # editable stepper input w/ "last time" hint
    │   ├── ModeToggle.js         # one-way / out-and-back switch
    │   ├── PhaseRing.js          # the running screen's animated progress ring
    │   └── TrendChart.js         # dependency-free bar chart for History
    ├── screens/
    │   ├── HomeScreen.js         # front menu
    │   ├── RunningScreen.js      # active session
    │   ├── HistoryScreen.js      # past sessions + trends
    │   └── SessionDetailScreen.js
    ├── constants/theme.js        # colors, spacing, type scale
    └── utils/format.js           # distance/time/pace/date formatting
```

**Data flow, in one sentence:** `HomeScreen` reads/writes `SessionContext` (in
meters/seconds); pressing **Start Run** navigates to `RunningScreen`, which starts
`useGPSTracking` + `useIntervalTimer`, plays cues via `audioService`, and — on finish —
writes a session object through `storageService`, which both screens (`HistoryScreen`,
`SessionDetailScreen`) and the next visit to `HomeScreen` read back from.

### Why these choices

- **Expo, not bare React Native CLI.** Zero Xcode/Android Studio setup to get GPS,
  maps, audio, and haptics working — you can be testing on your own phone via Expo Go
  in minutes.
- **Context + `useReducer`, not Redux.** There's exactly one piece of meaningful
  cross-screen state (the pending run's settings). A reducer gives the same
  predictable, action-based updates Redux is known for, with no extra dependency.
- **AsyncStorage, not SQLite.** A jogger logging even a few runs a week for years is
  still a tiny amount of JSON. `storageService.js` is the *only* file that knows how
  data is persisted — swapping it for `expo-sqlite` or a cloud backend later (Firebase,
  Supabase, your own API) means changing that one file, not any screen.
- **`react-native-maps`, not `expo-maps`.** `expo-maps` is Expo's newer library but is
  still alpha and requires a custom dev build (no Expo Go support). `react-native-maps`
  is mature and — important for a quick start — **works inside Expo Go with no API key
  at all**. You'd only need a Google Maps API key if you later build a standalone app
  for the Play Store (see §4).
- **`expo-audio`, not `expo-av`.** `expo-av` is Expo's older, legacy audio/video API;
  `expo-audio` is its actively-developed successor and is what current Expo docs lead
  with.

### Design language ("Dawn Run")

The color system is functional, not decorative: warm sunrise-amber means **jog/effort**,
cool dawn-blue means **rest/recovery**, everywhere in the app (the phase ring, the trend
charts). All live numeric readouts (distance, countdowns, pace) use tabular figures so
digits don't jitter in width as they update every second. The Running screen's
signature element is `PhaseRing` — an SVG progress ring that visually drains as the
current jog/rest phase runs out, with a slow ambient "breathing" pulse layered on top —
so a single glance tells you both *what you're doing* and *how much longer*, without
reading text mid-stride.

---

## 2. How each requirement is implemented

| Requirement | Where |
|---|---|
| Real-time GPS, cumulative distance, auto-end at target | `useGPSTracking.js` (tracking) + `RunningScreen.js` (the `useEffect` watching `gps.distance >= targetMeters`) |
| Home screen inputs + last-session hints | `HomeScreen.js` + `NumberStepperInput.js` |
| Start/jog/rest beep sequence | `useIntervalTimer.js` (phase state machine) + `audioService.js` (playback), wired in `RunningScreen.js`'s `handlePhaseChange` |
| One-way / out-and-back modes | `ModeToggle.js`, `MODES` in `SessionContext.js`, halfway turn-around effect in `RunningScreen.js` |
| Progressive overload | `SessionContext.js` loads `getLastSettings()` on mount and pre-fills the form; `NumberStepperInput`'s "Last time" hint |
| Session logging (date, distance, intervals, total time, route, mode) | `storageService.saveSession()`, called from `RunningScreen.finishSession()` |
| History list + tap-through + trends | `HistoryScreen.js` (list + `TrendChart`) + `SessionDetailScreen.js` (full detail + route map) |

**Distance semantics, explicitly:** "distance" throughout this app means *cumulative
path length* (like an odometer — every GPS segment travelled, summed), not straight-line
displacement from the starting pin. That's the only definition compatible with
out-and-back mode, where displacement would end near zero even after a full run.

---

## 3. Running it

**Prerequisites:** [Node.js LTS](https://nodejs.org), and the **Expo Go** app on a
physical phone (App Store / Google Play) — GPS tracking needs a real device with real
movement, so a simulator won't give you a meaningful test of the core feature.

```bash
# 1. Unzip the project, then from inside it:
npm install

# 2. If npm install complains about peer-dependency versions (this happens
#    whenever a newer Expo SDK has shipped since this was written), let Expo's
#    own resolver fix versions for you instead of fighting npm manually:
npx expo install expo-audio expo-haptics expo-keep-awake expo-location \
  expo-status-bar react-native-maps react-native-svg @react-navigation/native \
  @react-navigation/native-stack react-native-screens react-native-safe-area-context \
  @react-native-async-storage/async-storage

# 3. Start the dev server
npx expo start
```

Scan the QR code with the Camera app (iOS) or the Expo Go app (Android). Grant location
access when prompted, then walk/jog a short loop outside to see the distance and map
update live.

> The three audio cues are already generated and committed as real `.wav` files —
> nothing else to set up for sound. If you want to change their pitch/length/pattern,
> edit and re-run `scripts/generate_sounds.py`.

### Maps API key — when you actually need one

You do **not** need a Google Maps API key to develop or test via Expo Go; maps render
with no key required (Apple Maps on iOS, Google Maps on Android). You'd only need a
key if you build a standalone binary for distribution (`eas build`) — at that point,
see Expo's [react-native-maps guide](https://docs.expo.dev/versions/latest/sdk/map-view/)
for getting an Android key and adding it under `android.config.googleMaps.apiKey` in
`app.json`. Without it, a production build's map tiles just won't render on Android —
GPS tracking, distance, intervals, and logging all still work correctly regardless.

---

## 4. Known limitations & natural next steps

- **Foreground tracking only.** GPS and the interval timer pause if the app is
  backgrounded or the screen locks — `expo-keep-awake` (used in `RunningScreen.js`)
  keeps the screen on during a run specifically to avoid this, but if you background
  the app manually (e.g. to answer a call), tracking will pause until you return. Full
  background tracking is possible via `expo-location`'s `startLocationUpdatesAsync` +
  `expo-task-manager`, at the cost of more setup and an "Always" location permission
  prompt — a reasonable v2 feature.
- **No crash/interruption recovery.** If the app is killed mid-run, that run's progress
  isn't recovered. Periodically persisting partial state would fix this.
- **Units are metric (km) throughout.** Swapping to miles is a one-line change in each
  screen's conversion factor, or could be made a Settings toggle.
- **Local storage only.** Session logs live in `AsyncStorage` on-device; see
  `storageService.js`'s header comment for how to swap in a cloud backend without
  touching any screen.

---

## 5. A note on iterating further

This is a full Expo project laid out as normal source files — if you use **Claude
Code**, you can point it at this folder and keep iterating locally (adding a Settings
screen, a miles/km toggle, background tracking, etc.) the same way you'd work with any
other codebase.
