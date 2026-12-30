# Pahunch

**A circuit lab that runs on a phone, works offline, and can be used by touch and sound alone.**

### Try it: [pahunch-delta.vercel.app](https://pahunch-delta.vercel.app)

It is made for phones. Open it in Chrome, then add it to your home screen to use it without a connection.

![Four phone screens: the home menu, a circuit in Build mode with its bulb lit, the Sparsh gesture guide, and the Learn games](docs/images/screens.png)

*Left to right: home, Build mode with a running circuit, the Sparsh gesture guide, and Learn.*

Built by team Stark Industry Interns at STEM FOR IMPACT 2026, a 24-hour hackathon at Presidency University.

## The problem

Without an electronics lab, students learn circuits from diagrams they can't test. A typical circuit simulator doesn't help a blind student either, because it depends on seeing the screen.

Pahunch turns a basic Android phone into a small DC circuit lab. It is in English and Kannada.

## Four ways to learn

| Mode | What you do | Works offline |
| --- | --- | --- |
| **Build** | Place parts on a 5×5 grid, run the circuit, and see which bulbs light and how brightly. | Yes |
| **Sparsh** | Build the same circuits by touch, with speech, sound and vibration instead of sight. | Yes |
| **Draw** | Draw a circuit on paper and photograph it. Pahunch reads the drawing and runs it. | Sample drawings only |
| **Learn** | Predict what a circuit will do (10 questions), or find what is broken (10 puzzles). | Yes |

There are eight parts: battery, bulb, resistor, switch, wire, ammeter, voltmeter and fuse. Pahunch also explains common mistakes, such as a short circuit, an open circuit or a missing battery.

### Sparsh: circuits without looking

*Sparsh* means "touch". The main gestures are:

| Gesture | What it does |
| --- | --- |
| Tap | Says where you are and what is there |
| Double-tap | Opens the part picker, then moves to the next part |
| Swipe | Moves one step, or places the chosen part in that direction |
| Two-finger tap | Runs the circuit |
| Two-finger hold | Describes the whole circuit |
| Two-finger swipe right | Undoes the last change |
| Three-finger tap | Repeats the help |

The full list is in [`src/sparsh/gestureMap.ts`](src/sparsh/gestureMap.ts). The spoken help and the on-screen guide are both made from that file, so they always match.

## How it works

```mermaid
flowchart LR
    B[Build] --> N[Netlist]
    D[Draw: photo read by Gemini] --> N
    S[Sparsh] --> N
    N --> V[Validator]
    V --> M[Circuit solver]
    M --> R[Result]
    R --> A[Animation]
    R --> H[Sound and vibration]
    R --> L[Learn feedback]
```

- **AI never does the physics.** Gemini only turns a photo into a list of parts. Every voltage and current comes from a deterministic solver that uses Modified Nodal Analysis ([`src/physics`](src/physics)).
- **One circuit format.** Build, Draw and Sparsh all produce the same netlist, so the same circuit gives the same answer in every mode.
- **Offline first.** The service worker saves the whole app, including the recorded English and Kannada voice clips. If you scan a drawing with no connection, the photo waits on the phone and is sent later (up to three photos).
- **The API key stays on the server.** Only [`api/scan.ts`](api/scan.ts) can read it.

More detail is in [`ARCHITECTURE.md`](ARCHITECTURE.md).

**Built with:** TypeScript, React, Vite, a PWA service worker, math.js, Vercel Functions and the Gemini API. The voice clips were generated with Sarvam Bulbul.

## Run it locally

You need Node 22.

```bash
git clone https://github.com/prithvipm412/pahunch.git
cd pahunch
npm install
npm run dev
```

Build, Sparsh and Learn need no keys. `npm run dev` doesn't run the photo-reading function, so to use Draw with your own photos, set `GEMINI_API_KEY` in your environment and run the app with the [Vercel CLI](https://vercel.com/docs/cli) (`vercel dev`). Without a key, the function returns a fixed demo circuit.

| Command | What it does |
| --- | --- |
| `npm test` | Runs the tests |
| `npm run typecheck` | Checks the types |
| `npm run build` | Makes the production build |

There are 269 tests, covering the solver, the Sparsh gestures, the audio, the editor and the answer to every Learn question. Type checks and tests run on every push to `main`.

## Project layout

| Folder | What's in it |
| --- | --- |
| `src/physics` | The circuit solver and validator |
| `src/build`, `src/draw`, `src/sparsh`, `src/learn` | The four modes |
| `src/audio` | Voice clips, sounds and vibration |
| `api` | The server function that reads photos |
| `content` | Puzzles, translations and voice-over text |

## Limits

- It covers DC circuits only, on a 5×5 grid.
- Draw can misread a messy or blurry drawing, so check the circuit before you run it.
- New photos in Draw need a connection, and they are sent to Google's Gemini API to be read.
- Vibration depends on the phone and browser.
