<p align="center"><img src="images/logo.png" alt="Parent Bridge logo" width="260" /></p>

# Parent Bridge

**Part of Wansa Learning Universe · IBM AI Builders Challenge – AI for Good**

Parent Bridge helps busy parents talk with their children about what they learned at school, in one short conversation each evening. It was built by a teacher, with IBM Bob, to close a gap found in real classroom data.

**Live demo:** https://parent-bridge.pages.dev
(Works on phone and laptop. Voice answer works best in Chrome.)

---

## Why I built this

My name is Ady Saputra Wansa. I am not a programmer; I am a teacher and the founder of Wansa School in South Halmahera, a remote region of North Maluku in eastern Indonesia. I built **Wansa Universe**, a free set of learning games for math, Indonesian language, and science. Since we shared it on October 27, 2026, about **460 students from 208 schools** in 57 regencies and cities across 24 provinces have played it. That real data showed me a gap that no game can close: a game tells us who played, not who understood. And parents never see that information at all.

## The problem

Most parents in South Halmahera work long, physical jobs: farming, fishing, and small trade. They want to help their children learn, but they do not know *what* their child learned today or *what to ask*. Teachers also cannot see, every day, which students need help.

## Challenge theme

**AI for Good.** Parent Bridge uses AI to bring families in a remote region into their children's learning, with one short conversation a night.

## How it works

Parent Bridge has three views:

| View | What happens |
| --- | --- |
| **Child** | The child reads a short lesson (example: the digestive system), then explains it back in their own words, by **typing or speaking**. The app gives a score and one friendly hint. |
| **Parent** | The parent gets a short message: what the child understood, what the child is still learning, and **one question to ask tonight, with the answer**. The parent taps "We talked about it". |
| **Teacher** | The teacher sees the whole class: who needs help today, which topic was missed most often, and which families talked at home. |

The child can answer in **English or Indonesian**. The whole app can switch between EN and ID.

## How AI is used

1. **Scoring is done by a clear rubric**, not by AI guessing. The rubric checks organs named (20), functions explained (30), correct order (30), and key ideas (20). The same answer always gets the same score.
2. **IBM Granite writes the words**: the hint for the child and the praise sentence for the parent. It runs on Cloudflare Workers AI (`@cf/ibm-granite/granite-4.0-h-micro`).
3. **Safety checks**: every Granite sentence is checked before it is shown. Off-topic, wrong-science, or unsafe text is replaced with a safe template. The parent's "answer" always comes from the lesson facts, never from AI. Granite's text is checked sentence by sentence: only sentences about the right organ are shown, and the label "Feedback by IBM Granite" appears only when Granite text is really used.
4. **Keyword lists do not get full marks**: an answer that only lists science words, without sentences, gets no points for functions or order, and the child is asked to explain in sentences.
5. **Offline fallback**: if there is no internet, the app scores the answer on the device and shows "Checked offline".

## Architecture

```mermaid
flowchart LR
    A["Phone or laptop browser<br/>index.html · app.js · style.css<br/>(Cloudflare Pages)"] -- "child's answer (JSON)" --> B["Cloudflare Worker<br/>worker/worker.js"]
    B --> C["1. Rubric<br/>score 0–100"]
    C --> D["2. IBM Granite 4.0 H Micro<br/>on Workers AI<br/>writes hint + parent sentence"]
    D --> E["3. Safety filter<br/>checks every sentence"]
    E -- "score, hint, parent message (JSON)" --> A
    A -. "no internet" .-> F["Offline rubric in app.js<br/>'Checked offline'"]
    A -. "voice in / read aloud" .-> G["Browser Web Speech API"]
```

| Part | Where | What it does |
| --- | --- | --- |
| **App** | `index.html`, `app.js`, `style.css` on Cloudflare Pages | Child, Parent and Teacher views; English and Indonesian; sends the child's answer to the Worker |
| **Worker** | `worker/worker.js` on Cloudflare Workers | Scores the answer with the rubric, asks IBM Granite for a hint and a parent sentence, then filters Granite's text sentence by sentence |
| **IBM Granite** | Cloudflare Workers AI, `@cf/ibm-granite/granite-4.0-h-micro` | Writes friendly words only; it never decides the score or the parent's answer |
| **Offline fallback** | `app.js` | The same rubric runs on the phone when there is no internet |
| **Voice** | Browser Web Speech API | Speech to text for the child's answer, and a gentle read-aloud for parents; no audio is stored |

There is no database: the demo class is simulated inside `app.js`, so no student data leaves the phone except the answer text sent for checking.

## Voice answer

Many young children find typing hard. They can press **🎤 Speak / Bicara** and talk. Their words become text, which they can fix before checking.
- Uses the browser's built-in speech recognition (needs internet and Chrome).
- **No recording is saved** by Parent Bridge.
- Speech is turned into text by the browser's speech service (in Chrome, this is Google). Parent Bridge does not store any audio.

## Privacy

- This demo uses **simulated students only**. No real student data is stored.
- No child names are entered in the demo.
- No voice recordings are kept.

## Feasibility and cost

- **Nothing to install.** Parent Bridge opens in the phone's browser. Tested on Android (Chrome) and iPhone (Safari).
- **Works with weak internet.** The rubric runs on the phone, so checking still works offline ("Checked offline"). Only Granite's words need the internet.
- **Very low running cost.** Based on Cloudflare's published prices for IBM Granite 4.0 H Micro ($0.017 per million input tokens, $0.112 per million output tokens, November 2026), one answer (about 600 input and 150 output tokens) costs about **$0.00003**. Cloudflare's free allowance of 10,000 Neurons per day covers roughly **4,000 answers a day**. One class of 25 children needs far less.
- **Ready to pilot.** Wansa School (grades 4–6) will pilot Parent Bridge from January 2027 with real accounts and parent consent. In the pilot, the parent message will be sent through **WhatsApp**, the app parents here already use, so they never need to open a new app. (In this prototype, the message appears in the Parent view.) Wansa Universe, the school's free learning game, already reaches students in 208 schools across 57 regencies and cities in 24 provinces, so there is a ready channel to grow.

## Add a new topic

The learning loop is the same for every topic. A teacher only writes two things:

1. **The lesson**: a short title, a picture, and one fact per step (see `LESSON_IMAGES` and the lesson cards in `app.js`).
2. **The rubric**: the key parts, the words that show each part's job, the right order, and the key ideas (see `RUBRIC` in `app.js` and `ORGANS` / `CONCEPTS` in `worker/worker.js`).

The scoring, hints, IBM Granite feedback, safety checks, parent message and teacher view all work from these two pieces. Next topics for the pilot: the water cycle and food chains (science), then math and Indonesian topics linked to the Wansa Universe games.

## Built with

- HTML, CSS, JavaScript (no framework)
- **IBM Bob** – planned and wrote the app code
- **IBM Granite** on Cloudflare Workers AI – child hints and parent messages
- Cloudflare Pages – hosting

## How IBM Bob was used

IBM Bob was the **main development tool** for Parent Bridge. I am a teacher, not a programmer, so Bob worked with me step by step.

**How we worked**
1. **One shared plan file.** `parent-bridge-plan.md` describes the goal, the three views, the rubric and the privacy rules. Bob read it at the start of each session, so it kept the same picture of the project.
2. **Plan mode first.** For each feature, Bob proposed the steps and a task list, and I checked them as the teacher.
3. **Agent mode to build.** Bob then wrote and edited the files, ran the checks, and fixed what failed.

**What Bob built**
- The app itself: the Child, Parent and Teacher views, the lesson cards and the English / Indonesian switch.
- The **rubric** and its **test answers** (strong, partial, weak and keyword-list samples) to make sure the same answer always gets the same score.
- The **IBM Granite connection** through the Cloudflare Worker, with the **offline fallback** in `app.js`.
- **Voice answers**, including a fix for Android phones that repeated words.
- The teacher statistics, the demo guide, the parent **Listen** button and the keyword-list check in the app.
- Git setup and the first pushes to this repository.

After the Bob trial credits ran out, a few small fixes (colours, wording and Worker tuning) were made outside Bob and committed through Bob IDE's Source Control.

## Files

```
index.html        app page
style.css         design
app.js            app logic, rubric, offline fallback, voice answer
images/           digestive system diagram and organ icons
worker/worker.js  Cloudflare Worker (rubric + IBM Granite + safety checks)
parent-bridge-plan.md  project plan used with IBM Bob
```

## Run it yourself

Open `index.html` in a browser, or visit the live demo. The voice button needs an `https` address, so test voice on the live demo.

## About

Made by Ady Saputra Wansa, teacher and founder of **Wansa School**, South Halmahera, Indonesia.
Wansa School's free learning game, **Wansa Universe**, is already played by students across Indonesia. Parent Bridge is the next step: bringing that learning home to parents.

*"Dari Halmahera, untuk dunia."*
