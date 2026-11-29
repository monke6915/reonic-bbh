# Site-visit check: a second pair of eyes for the first visit to a home

**When an installer's salesperson visits a home for a solar or heat pump offer, the app checks each photo while they are still in the room, and before they leave it tells them what is still missing. The office gets every answer with the photo or the words it came from.**

A hackathon prototype of a feature for an installer's site-visit app, built at Big Berlin Hack 3 (28 to 29 Nov 2026, Berlin) for Reonic's track by team Horúce Mačičky. Not made by, affiliated with or connected to Reonic.

- **Video (2 min):** [VIDEO LINK]
- **Read first:** [What it does](#what-it-does), [What we measured](#what-we-measured), [How it works](#how-it-works).

## What it does

**For the salesperson, in the house:**

1. **After each photo, a quick answer.** The app sends each photo to the engine as it is taken and shows "checked", "retake" with the reason ("Blurry", "Too dark"), or "for the office" when a person has to judge it (for example a closed cover that only an electrician may open). Nobody picks a checklist slot; the photo is filed for them.
2. **Before leaving, one last check.** "Before you leave" lists what is still missing or doesn't add up, for example the homeowner said "redone recently" but the photo shows an old fuse board, while the salesperson can still fix it.
3. **A voice agent (built, no measured run).** With the homeowner's agreement the app listens. The agent is built to say a short line by itself when something matters, answers questions after "hey agent", and looks up facts said in the house on the web with Tavily. Its spoken lines are wired to Gradium text to speech (streaming).

**For the office:**

4. **Every answer with its evidence.** A link per visit shows each checklist answer with the photo or the quoted words it came from, and any correction made on site.
5. **Searching across visits.** Asking past visits for something small and specific, with the quoted line the answer comes from. This is a prototype on a separate branch of the engine; it is not in this repository's build yet.

## What we measured

- **Photo check:** on 9 real phone photos taken by a team member, with the expected answers written by hand before any run, 27 of 27 right over 3 runs, median 3.3 s per photo (engine `b698282`).
- **Our drawn test visit:** 25 of 25 photo answers as expected over 5 visits, the blurred photo sent back every time (live engine `b698282`).
- **Before leaving:** 5 of 5 end-of-visit test cases flag the missing fact or the said-against-seen conflict with its quote and photo, and clear once fixed.

## How it works

Two screens: **the iPhone app** for the salesperson in the house, and **the engine's web planner page** (`/reonic-ui`) for the planner in the office, showing the same visit. Behind the app are two services: **the engine** (photos, checklist, flags, corrections) and **a small speech relay** (speech to text, lookups, the app's spoken voice). What happens at each photo and what happens only at a full check:

1. **At each photo (seconds): the photo check.** The rep takes a photo in the app. It then shows one of: checked, retake (a short line that names the reason, for example "Blurry" or "Too dark"), for the planner (specialist review, for example a closed cover that only an electrician may open), can't tell, or not checked (the engine did not answer; nothing is claimed). Boxes on the photo mark what the check looked at.
2. **A retake replaces the bad photo.** The next photo is sent as its replacement; the old one and everything concluded from it are dropped.
3. **At each photo, and fully at a check: the checklist fills itself.** The app never asks the rep to pick a slot. At each photo the engine files it into a photo slot and updates the flags; the full check ("Before you leave", or after each turn of the conversation; it takes longer than a photo check) re-sorts all photos across the visit and fills answers from the photos and the conversation. Each answer carries a value, a status (filled, unknown, conflict, needs a person, signature for a person only), its evidence (the photo or the transcript quote) and a confidence value. In our script every answer filled from the conversation carried its quote; the confidence value is not measured.
4. **Flags for the planner.** For example: old meter cabinet, replacement likely; possible asbestos roof, specialist to confirm; closed cover, not verified. The red count on the camera screen is the number of open flags. "Before you leave" runs one more full check and lists the open flags (one known exception under [Where it fails](#where-it-fails)). A fact the offer depends on that nobody has recorded yet (for example the hot-water setup or the roof pitch (items of Reonic's checklist on `b698282`; the bundled checklist has its own)) is listed there too, with the checklist item it belongs to, the distance to the neighbours included: 3 of 3 runs on engine `b698282`, laptop script making the app's calls. A visit left before any photo reads "nothing captured yet" with its 7 missing lines (2 of 2).
5. **The conversation (built).** With the homeowner's agreement the app cuts the microphone into pieces at the pauses and sends each piece to the speech relay, where Gemini writes it down (`ios/SiteVisit/OnSite/Listener.swift`, `reonic/stt_relay.py`). The conversation goes to the engine after each turn, so answers and conflicts between what was said and what a photo shows can fill in. When someone asks or states a fact worth checking, the relay runs one Tavily web search and answers only from the results, with the sources (`assist` in `reonic/stt_relay.py`; one recorded run, see [Partner technologies](#partner-technologies)). The app's short spoken lines are Gradium text to speech, streamed through the relay (`ios/SiteVisit/OnSite/StreamPlayer.swift`; built, no recorded call of that route).
6. **The rep's correction.** The rep sets an answer in the app ("Edited by you", `OnSiteModel.swift`, `correct`), the planner on the web page; both go to `POST /api/refine`, and every later check keeps the edit as evidence. On engine `b698282` (laptop script making the app's calls), the correction cleared its conflict 3 of 3 times in 0.33 to 0.35 s.

## Partner technologies

| Partner | What it does here |
|---|---|
| Google DeepMind (Gemini) | Checks every photo at capture, sorts photos into checklist slots, extracts facts from the conversation |
| Gradium | Speech: the voice notes and the app's spoken lines |
| Tavily | Equipment datasheet lookups, cited with their source |
| ClickHouse | Stores flags and corrections for the office |

## Setup

#### Engine

Checked on a fresh clone on Windows with no keys and no Reonic data (Sun 29 Nov 10:33, an earlier tree): it installs, boots and serves the bundled synthetic checklist.

Windows (PowerShell):

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python -m reonic.demo_server --port 8765
```

On macOS or Linux use `source .venv/bin/activate` and `cp .env.example .env`. If PowerShell blocks the activation script, run `Set-ExecutionPolicy -Scope Process Bypass` first, or use `.venv\Scripts\activate.bat` in cmd. `.env.example` lists names only; fill in your own values.

**Try it offline:** to see it without running anything, watch the video. To run it, open `http://127.0.0.1:8765/reonic-ui` on your own machine (the team's server is not open to the public). Without Gemini access an uploaded photo shows "not checked: offline server"; the checklist and the pages work.

- **Gemini:** set `VERTEX_PROJECT` (or `GOOGLE_CLOUD_PROJECT`) and run `gcloud auth application-default login`, or set `GEMINI_API_KEY`. Without either the engine runs offline and cannot read new photos; its pages say so.
- **Speech relay** (the app's listening, lookups and voice): `python -m reonic.stt_relay --port 8770 --engine-url http://127.0.0.1:8765`. Same Google access; `GRADIUM_API_KEY` for the voice; `TAVILY_API_KEY` optional.
- **Optional:** `GRADIUM_API_KEY`; `TAVILY_API_KEY` (works without); `VONAGE_API_KEY`, `VONAGE_API_SECRET`, `VONAGE_FROM`; the visit-token switch (`.env.example` turns it off for a local run; a shared server must keep it on, so every visit needs its token); `REONIC_DATA_DIR`, `REONIC_IMAGES_DIR` if you have Reonic's hackathon data (not in this repository).
- **Routes:** see [API](#api).
- **Tests:** `python -m unittest reonic/tests/test_public_clone_and_killer_flow.py reonic/tests/test_listener_adapter.py -v` and `node --test reonic/tests/test_overlay.mjs reonic/tests/test_client_qa.mjs`.

#### iPhone app

From the app's own notes (`ios/README.md`); not rerun for this README.

1. A Mac with Xcode 16 or newer; once: `sudo xcodebuild -license accept`.
2. Open `ios/SiteVisit.xcodeproj`, pick an iPhone or a simulator (iOS 17 and up), press Run. After adding files: `cd ios && xcodegen generate`.
3. In the app, More > Engine: the address of your engine (the built-in default is the placeholder `https://your-engine.example`). The app holds no keys.

## License

MIT, see `LICENSE`.
