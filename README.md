# Campus Tour-Guide Rover — Simulation

A 2D simulation of an **autonomous campus tour-guide rover** for
**H.H. Rajah's College, Pudukkottai**. The rover drives a loop around a stylized
campus map, stops at five key places, and **narrates each stop in Tamil and
English** — the way the real rover will guide visitors, parents and new students
around the campus.

This simulation is the software twin of the physical rover being built for the
**Cyberwave Builders Program** (simulation-first development: the tour logic,
narration and stop sequence are proven here before the hardware drives them).

## Two modes

The app has two tabs at the top:

1. **🤖 Simulation Tour** — the canvas rover tour described below.
2. **📍 Live Location Guide** — a real-location guide for visitors. Tap
   **"📍 Live Location — அருகில் உள்ள இடங்கள்"**, allow location, and the guide
   scans the places around you: every place is listed **nearest-first with its
   distance in km**, each card explains the place's **speciality in Tamil**, and
   the guide **speaks** the nearest place aloud ("உங்களுக்கு மிக அருகில் …").
   Tapping any card (or map marker) speaks that place's explanation and shows
   its details, with a Google Maps **வழி காட்டு** (directions) link.

### Live Location Guide places

Five campus stops (Main Gate, Library, Auditorium, Science Block, Heritage
Point — each with slightly offset coordinates) plus seven real places around
Pudukkottai, each with a Tamil speciality explanation:

| Place | Tamil | Speciality (summary) |
|-------|-------|----------------------|
| Pudukkottai Palace & Museum | புதுக்கோட்டை அரண்மனை மற்றும் அருங்காட்சியகம் | Royal history of Pudukkottai |
| Narthamalai | நார்த்தாமலை | 9-hill heritage site, Vijayalaya Choleeswaram temple |
| Sittannavasal | சித்தன்னவாசல் | Jain rock-cut cave with ancient paintings |
| Kudumiyanmalai | குடுமியான்மலை | Rock-cut temple + musical inscriptions |
| Thirumayam Fort | திருமயம் கோட்டை | Hill fort with wide views |
| Avudaiyar Koil | ஆவுடையார் கோயில் | Athmanathaswamy temple, famous sculptures |
| Viralimalai | விராலிமலை | Murugan hill temple + peacock sanctuary |

A **Leaflet + OpenStreetMap** map shows your position (blue dot) and all place
markers; if the map CDN fails to load, the map hides and the cards/voice keep
working. If location is denied or times out, a friendly Tamil message explains
what to do and the simulation is unaffected. Places can also be browsed and
heard **without** turning location on.

> **Note:** live location (like voice features) needs **HTTPS or localhost** —
> GitHub Pages is HTTPS, so it works once deployed. Your location is never
> stored or sent anywhere; it is only used on-device to compute distances.

## The tour (Simulation mode)

| # | Stop | Tamil |
|---|------|-------|
| 1 | Main Gate | முதன்மை நுழைவாயில் |
| 2 | Library | நூலகம் |
| 3 | Auditorium | கலையரங்கம் |
| 4 | Science Block | அறிவியல் கட்டடம் |
| 5 | Heritage Point | பாரம்பரிய இடம் |

At every stop the guide panel shows the narration in **Tamil and English**, and the
rover **speaks it aloud** (browser speech synthesis — a Tamil voice is used
automatically when available, with an English fallback).

## Features

**Simulation Tour mode**
- **Animated 2D campus map** (HTML5 Canvas) — buildings, trees, dashed tour path,
  numbered stop markers, and a rover with wheels, camera mast and direction light.
- **Controls:** Start Tour · Pause/Resume · Next Stop · Speed (1× / 2× / 3×).
- **Live HUD:** battery %, distance covered (metres), current stop.
- **Narration panel:** current stop name (English + Tamil), stop progress dots,
  Tamil + English narration text, and a stop checklist.
- **Voice language switch:** Tamil / English / Tamil + English, plus Stop voice.
- The rover waits at each stop while narrating; **Next Stop** sends it on.

**Live Location Guide mode**
- **Live location scan** (`navigator.geolocation`, high accuracy) → all 12
  places sorted nearest-first with km distance badges; nearest place
  highlighted and spoken in Tamil with its speciality.
- **Tamil speciality explanations** for every place; tap a card or map marker
  to hear it, replay it, or open Google Maps directions.
- **Leaflet map** (OpenStreetMap tiles) with user marker + place markers,
  auto-fitted to you and the three nearest places; graceful fallback if the
  CDN is unavailable.
- **Friendly Tamil error handling** for denied/timed-out location; browsing
  and voice work without location too.

## How to run

No build step — one self-contained `index.html`.

- **Locally:** open `index.html` in any modern browser (Chrome recommended for the
  best Tamil voice). The simulation works offline except the optional Google
  Fonts; the Live Location Guide's map needs internet, and **geolocation needs
  HTTPS or localhost** — serve locally with e.g. `python3 -m http.server` to test
  location, or just use the deployed page.
- **Online (GitHub Pages):** push this folder to a GitHub repo → *Settings → Pages →
  Deploy from branch*.

## Tech used

- HTML5 Canvas 2D for the map and rover animation (`requestAnimationFrame`)
- Vanilla JavaScript — waypoint navigation, distance/battery simulation
- Web Speech API (`speechSynthesis`) for Tamil + English narration
- Geolocation API + Haversine distance sorting for the Live Location Guide
- Leaflet 1.9.4 + OpenStreetMap tiles for the real-location map (CDN, with fallback)
- Google Fonts: Inter + Noto Sans Tamil (optional; system fonts as fallback)

## Roadmap to the real rover

1. **Now:** this simulation — tour route, stop logic, bilingual narration.
2. **Next:** connect the same stop/narration data to the physical rover
   (Cyberwave UGV platform) — waypoint driving + obstacle stop.
3. **Later:** voice questions from visitors (Tamil speech recognition, reusing the
   Kural Vazhi engine) and a visitor-facing display on the rover.

## Built by

**Narasimma Varman** — BA Tourism & Travel Management, H.H. Rajah's College, Pudukkottai.
HackOdisha 6.0 · Cyberwave Builders Program (Simulation track).
