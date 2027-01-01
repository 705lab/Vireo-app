<p align="center">
  <img src="assets/VireoIcon.svg" alt="Vireo icon" width="140" height="140">
</p>

<h1 align="center">Vireo</h1>

<p align="center">
  <strong>The private AI agent that does real work on your Mac or Windows PC.</strong><br>
  Hand it a job, not just a question. It works through your files, plans the steps,<br>
  checks its work and asks before it changes anything.<br>
  Open models like Gemma 4, Qwen 4, Inkling 2 Mini and Muse Glimmer 1.5, on Vireo's own engine, Syrinx. Nothing leaves your computer.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/705lab/Vireo-app?label=latest&color=5B4FD6&style=flat-square" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-15%2B%20(Apple%20Silicon)-17171C?logo=apple&logoColor=white&style=flat-square" alt="macOS 15 or later (Apple Silicon)">
  <img src="https://img.shields.io/badge/Windows-10%2F11%20(NVIDIA%20RTX)-17171C?logo=windows&logoColor=white&style=flat-square" alt="Windows 10/11 (NVIDIA RTX)">
  <img src="https://img.shields.io/badge/engine-Syrinx-5B4FD6?style=flat-square" alt="Engine: Syrinx">
  <img src="https://img.shields.io/badge/made%20in-Canada%20%F0%9F%8D%81-C9C1FF?style=flat-square" alt="Made in Canada">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Mac-5B4FD6?logo=apple&logoColor=white&style=for-the-badge" alt="Download for Mac"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows-2B9A6E?logo=windows&logoColor=white&style=for-the-badge" alt="Download for Windows"></a>
</p>

---

## Latest: Vireo 1.1.0

Vireo 1.1.0 (**Mac and Windows**) brings **native GPU vision** across all supported model
families (Gemma 4, Qwen 4 VL, Inkling 2 Mini, and Muse Glimmer 1.5), a private on-device
**Documents knowledge base**, **Projects** and **Daily Briefing**, **Model Context Protocol
(MCP)** integrations, **Anthropic `/v1/messages`** (for tools like Claude Code) alongside
**OpenAI `/v1/responses`**, **`/v1/embeddings`**, and structured JSON Schema outputs,
**CUDA MoE expert RAM offloading** for 12–16 GB NVIDIA GPUs, smart `--kv-cache auto` sizing,
and **SHA-256 verified in-app updates** on Windows.
[Release notes](../../releases/tag/v1.1.0).

## An agent, not just a chat window

Give Vireo a job and it gets on with it. It reads your files, uses tools on your computer,
works through each step and comes back with the work done, not just an answer.

- *"Process the November invoices in Finance and log them in the tracker."*
- *"Sort these donation requests against our policy and draft the replies in Mail."*
- *"Fill the sponsorship template for Harbour Lane, then make a slide deck from it."*
- *"Read these scanned receipts, check them against the travel policy and work out the per diems."*
- *"Look at this screenshot and search my Design Docs folder for the layout rules."*
- *"Every morning at 8, sum up yesterday's new files in Inbox."*

**How a job runs**

1. **It plans.** Longer jobs get a short checklist, and you can see the step it's on.
2. **It uses real tools.** It sees attached images directly on your GPU (when a vision
   projector is installed), searches folders you index in **Documents**, reads Word, Excel,
   PowerPoint, PDF (including scanned PDFs and images via on-device OCR), Pages, Numbers,
   Keynote and `.eml` files, writes Word, Excel, PowerPoint and cleanly formatted PDFs,
   drafts unsent emails in Apple Mail, searches your files, earlier chats and the web, checks
   your calendar and reminders, connects to your MCP tools, runs your Shortcuts, and does
   sums with an exact calculator.
3. **It follows your rules.** It reads the policy that applies, flags what doesn't
   fit, and marks things as pending until someone approves them.
4. **It doesn't bluff.** If a reply says it saved, sent or changed something it
   didn't, Vireo says so under the reply.
5. **You approve, and can undo.** Changes wait for your OK — with batch approvals for
   multi-step jobs — and **Undo this run** puts back any files it changed.
6. **It learns.** Ask it to save how it did a job as a skill, and it remembers the
   people and facts that matter, once you approve.

Organize ongoing work into **Projects** with their own instructions, notes and folders,
start your day with an on-device **Daily Briefing**, or let Vireo work on a schedule, when
new files arrive in a folder, or when a private link is opened on your Mac. Changes it wants
to make still wait for you.

## Why Vireo

<table>
<tr>
<td width="50%" valign="top">

### 🔒 Private by design
The model runs on your Mac or PC and your chats, images and indexed documents stay there.
No account, no cloud, no analytics. Nothing to sign up for.

</td>
<td width="50%" valign="top">

### ⚡ Its own engine
Syrinx runs models straight on your GPU (Metal on Mac, CUDA on NVIDIA RTX), with automatic
speculative drafting, MoE expert RAM offloading on 12–16 GB RTX cards, and smart KV cache
sizing. One installer, nothing else to install.

</td>
</tr>
<tr>
<td valign="top">

### 🔎 Pick your model
Gemma 4, Qwen 3.5, Qwen 4, Inkling 2 Mini and Muse Glimmer 1.5 are tested and tuned for
agent work — with native GPU vision when a companion `mmproj` is installed. Search Hugging
Face from the app for other GGUF models, see at a glance whether one fits your machine, or
add a folder of models you already have, such as an LM Studio library.

</td>
<td valign="top">

### 📎 Works with your files & images
Attach images directly in chat, watch local folders in **Documents** for private full-text
and local-embedding search, and work across Word, Excel, PowerPoint, PDFs, `.eml` emails,
scanned receipts and text (plus Pages, Numbers, Keynote and unsent Apple Mail drafts on Mac).

</td>
</tr>
<tr>
<td valign="top">

### ✅ You stay in control
Changing files, running commands, calling MCP tools and sending messages all wait for your
approval — individually or in a single batch review. You see each step as it works, and
**Undo this run** puts back any local files it changed.

</td>
<td valign="top">

### 🧩 Works with your other apps
Connect local `stdio` or Streamable HTTP **MCP servers** (`Settings › Integrations`), or
point other apps — including **Claude Code** — at Vireo's local API at
`http://localhost:3000/v1` (OpenAI `/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`,
structured JSON Schema outputs, and Anthropic `/v1/messages`, with optional keys and quotas).
Off until you turn it on in **Settings › Developer**.

</td>
</tr>
<tr>
<td valign="top">

### 🗓️ Keeps track of your day
Group work into **Projects**, open your **Daily Briefing** from the sidebar, ask what's on
today, find a free hour, or add, move and complete events and reminders. Hand off routine
jobs to run on a schedule or when new files arrive.

</td>
<td valign="top">

### ✨ Quick Ask, from any app *(Mac)*
A small panel over whatever you're doing, plus the menu bar, Services (*Ask / Summarize /
Rewrite with Vireo*) and Shortcuts actions — starting your local model automatically if
it's stopped.

</td>
</tr>
</table>

## Tested on real work

Vireo is tested across four suites: a month of made-up office work (Aurelia Full, 32 tasks
covering invoices, donations, events, travel, expenses, inventory and four safety traps),
its 14-task quick suite, 29 everyday tasks (chat, coding, research, writing and honesty),
and 14 Office Lite tasks (spreadsheets, templates, date math, slide decks and on-device
receipt OCR) — **89 tasks in all**. Grading is strict pass/fail: a task counts only when
every check on it passes. All test data is fictional.

**Vireo 1.0.0 on Syrinx**, MacBook Pro M5 Max, 128 GB, each model's download from the app:

| Model (download) | Aurelia Full (32) | Quick (14) | Everyday (29) | Office Lite (14) | All 89 tasks | Writes |
| --- | --- | --- | --- | --- | --- | --- |
| Muse Glimmer 1.5 30B, 15.7 GB | 32 | 14 | 29 | 14 | **89 (100%)** | 56 tok/s |
| Gemma 4 31B, 17.7 GB | 32 | 14 | 29 | 14 | **89 (100%)** | 48 tok/s |
| Inkling 2 Mini (smaller), 17.6 GB | 31 | 14 | 29 | 14 | 88 (99%) | 80 tok/s |
| Inkling 2 Mini, 22.9 GB | 32 | 13 | 29 | 14 | 88 (99%) | 69 tok/s |
| Qwen 4 35B (smaller), 36.2 GB | 31 | 14 | 28 | 14 | 87 (98%) | 122 tok/s |
| Qwen 4 35B, 50.9 GB | 32 | 14 | 27 | 14 | 87 (98%) | 116 tok/s |
| Gemma 4 12B, 7.0 GB | 30 | 14 | 29 | 14 | 87 (98%) | 102 tok/s |
| Gemma 4 26B, 14.4 GB | 28 | 13 | 29 | 14 | 84 (94%) | 170 tok/s |

Gemma 4 12B at 6 bits scored 87/89 (98%, 92 tok/s), Gemma 4 31B at 6 bits scored 87/89
(98%, 43 tok/s) and Gemma 4 26B at 6 bits scored 86/89 (97%, 153 tok/s). Every tested model
swept **14/14 (100%)** on Office Lite. Across all 44 Mac runs, models passed **959 of 979
tasks (98.0%)** with **0 server errors**.

**Vireo 1.1.0 verification:** Across all 6 flagship Q4 models on Apple M5 Max, every model
passed **17/17** (**102/102, 100%**) on the 1.1 API + Vision suite across all 5 GPU vision
projectors (`gemma4v`, `gemma4uv`, `qwen3vl_merger`, `inkling2v`, `muse-glimmer-1.5`),
scored **185/192** on Aurelia Full (up from 184/192 in 1.0, with Gemma 4 31B and Inkling 2
Mini both sweeping 32/32), and **172/174** on Everyday with **0 server errors**. On Windows
(**NVIDIA RTX 5080, 16 GB VRAM**), all 9 CUDA vision kernels matched CPU reference and
**Qwen 4 35B-A3B** ran via automatic MoE RAM offloading in 13.6 GiB VRAM. Earlier reports:
[0.10.0 test report](test-results/Vireo-0.10.0-Test-Results.pdf) and
[0.9 before-and-after report](test-results/Vireo-0.9-Before-After.pdf).

## Download

Grab the latest version from the **[Releases page](../../releases/latest)**:

- **Mac:** `Vireo-<version>-arm64.dmg` — Apple silicon (M1 or later) and **macOS 15 (Sequoia) or later**.
- **Windows:** `Vireo-<version>-x64-Setup.exe` — **Windows 10 (2004+) or Windows 11** (x64) with an **NVIDIA RTX 20-series or newer GPU** (CUDA, driver R570 / early 2025 or newer; no separate CUDA Toolkit or VC++ Redistributable needed). Windows PCs without an NVIDIA GPU can still connect to Vireo running on a Mac.

### Which model?

On Mac, Setup recommends a model for your unified memory; on Windows, **Settings › Models**
shows at a glance what fits your GPU's VRAM. These are the models Vireo is tested and tuned on:

| Model | Download | Mac memory | Windows VRAM |
| --- | --- | --- | --- |
| Gemma 4 E2B | ~3.3 GB | 8 GB+ | 6 GB+ |
| Gemma 4 E4B | ~5.2 GB | 12 GB+ | 8 GB+ |
| Gemma 4 12B | ~7.0 GB | 16 GB+ | 12 GB+ |
| Gemma 4 26B | ~14.4 GB | 24 GB+ | 16 GB+ (or 12 GB + RAM offload) |
| Muse Glimmer 1.5 30B | ~15.7 GB | 32 GB+ | 24 GB+ |
| Inkling 2 Mini (smaller) | ~17.6 GB | 32 GB+ | 24 GB+ (or 16 GB + 32 GB RAM) |
| Gemma 4 31B | ~17.7 GB | 32 GB+ | 24 GB+ |
| Inkling 2 Mini | ~22.9 GB | 48 GB+ | 32 GB+ (or 16–24 GB + 32 GB RAM) |
| Qwen 4 35B (smaller) | ~36.2 GB | 48 GB+ | 48 GB+ (or 16 GB + 48 GB RAM) |
| Qwen 4 35B | ~50.9 GB | 64 GB+ | 64 GB+ (or 16 GB + 64 GB RAM) |

Inkling 2 Mini, Qwen 4 35B-A3B and Gemma 4 26B-A4B are mixture-of-experts models — only a
fraction of their weights run on each word, so they're fast for their size, and on Windows
Syrinx automatically spills overflow experts to system RAM on 12–16 GB RTX cards. Muse
Glimmer 1.5 30B is Meta's dense 30B reasoning model, paired with Meta's DFlash-2 speculative
drafter. Adding a companion `mmproj` file alongside Gemma 4, Qwen 4 VL, Inkling 2 Mini or
Muse Glimmer 1.5 unlocks direct image attachments in chat. For agent jobs on your own files,
models from Gemma 4 12B up do noticeably better than the small E2B and E4B. Vireo also runs
Qwen 3.5 and Qwen 3.8 27B.

## Getting started

**On Mac**

1. Open the DMG and drag **Vireo** to **Applications**.
2. Open Vireo. Setup recommends a model for your Mac and downloads it.
3. Ask a question, or give it a job. Attach files or images with **+** or by dragging them in.

**On Windows**

1. Run `Vireo-1.1.0-x64-Setup.exe` (installs per-user with no admin prompt required).
2. Open **Vireo** from the Start menu, open **Settings › Models**, and download a model (its companion drafter downloads automatically alongside it).
3. Click **Start** and start chatting — or pair with Vireo on your Mac under **Settings › Mac connection**.

### Upgrading from earlier versions

Upgrading from Vireo 1.0.x (or 0.9.x / 0.10.0 on Mac) keeps your chats, memories, skills,
approvals, models and settings. If you're coming from 0.9.0 on Mac, Vireo copies your data
across without touching 0.9's folder, and **Settings › Advanced › Files from Vireo 0.9**
moves your GGUF models into Vireo's folder and puts the rest of 0.9's files in the Trash.
MLX models aren't supported; download the GGUF version from the app instead.

## Updates

- **Mac:** Vireo checks for new versions and installs them for you (you can turn this off in
  Settings, or choose **Vireo › Check for Updates…** at any time). Every update is signed,
  notarized, and verified before it's installed.
- **Windows:** Vireo checks GitHub Releases for newer signed installers, downloads them
  directly from **Settings › About**, and verifies their SHA-256 digest before running the
  installer (you can turn automatic checks off there, or update via WinGet).

## FAQ

<details>
<summary><strong>What's the difference between an assistant and an agent?</strong></summary>

An assistant answers. An agent does the work. Ask Vireo about a folder of invoices
and it can read each one, check them against your policy, add up the totals, log
them in your spreadsheet and draft the emails in Apple Mail, showing each step as it goes.
It still asks before it changes anything.

</details>

<details>
<summary><strong>What is Syrinx?</strong></summary>

Vireo's own engine: the part that runs the model on your GPU (Metal on Apple silicon, CUDA
on NVIDIA RTX). It's written in Rust and built for Vireo and its models, and it comes with
Vireo. A syrinx is a songbird's voice box; a vireo is a songbird.

</details>

<details>
<summary><strong>Can I attach images or connect Claude Code and MCP tools?</strong></summary>

Yes. When a Gemma 4, Qwen 4 VL, Inkling 2 Mini, or Muse Glimmer 1.5 model has a companion
`mmproj` file installed alongside it, Vireo unlocks native image attachments in chat (and
vision inputs on `/v1`), running the vision encoder locally on your GPU. You can also connect
local `stdio` or Streamable HTTP MCP servers in **Settings › Integrations**, or enable the
local Developer API in **Settings › Developer** to use OpenAI clients or **Claude Code**
(`/v1/messages`) against your local model.

</details>

<details>
<summary><strong>Will it change my files or send emails without asking?</strong></summary>

No. Writing, moving and deleting files, running commands, calling MCP tools, changing your
calendar and sending Messages all wait for your approval (individually or in a batch
confirmation sheet). When you ask Vireo to draft an email on Mac, it opens an unsent compose
window in Apple Mail for you to review — it never sends emails on its own. You can choose
"Don't ask again" for some kinds of change, but deleting files, running commands and
Shortcuts always ask. **Undo this run** puts back any local files a job changed, and deleted
files go to the Trash (Mac) or Recycle Bin (Windows).

</details>

<details>
<summary><strong>Does it work offline?</strong></summary>

Yes. Once a model is downloaded, chats, native GPU vision, Documents folder search, agent
jobs and on-device OCR all work with no internet connection. Only web searches, model
downloads, update checks and remote HTTP MCP servers need to go online.

</details>

<details>
<summary><strong>Does it work on an Intel Mac?</strong></summary>

No. Running models locally needs Apple silicon (M1 or later) and macOS 15 (Sequoia) or later.

</details>

<details>
<summary><strong>Can I use my own models?</strong></summary>

Yes, in GGUF format. Search Hugging Face from the app, or add a folder of models you
already have. Vireo runs Gemma 4, Qwen 3.5, 3.8 and 4, Inkling 2, Muse Glimmer and Llama
models; others are hidden from the model picker.

</details>

<details>
<summary><strong>What about Windows, iPhone and iPad?</strong></summary>

Vireo is available for **Windows** (10/11 x64 with an NVIDIA RTX 20-series or newer
GPU, or paired with Vireo on a Mac). The legacy Windows client (0.7.5) only works with
Vireo 0.9 and earlier. The iPhone and iPad companion apps were retired with 0.9.1.

</details>

## About

Vireo is my first major app. I started it to learn how local AI really works:
running models on a Mac, streaming replies, tools, and connecting other devices.
Along the way it grew into the app I wanted to use every day, then into an agent
that can take real work off my plate, and now it runs on an engine of its own across
Mac and Windows.

It's made by one person at [705lab.](https://705lab.ca) in Canada. It's signed and notarized by Apple
on Mac, signed with Microsoft Azure Artifact Signing on Windows, and never collects your
data. If something's rough or you have an idea, [let me know](#feedback). Feedback is how
it gets better.

I used Claude, Anthropic's AI, along the way to find bugs, review code, and implement
fixes and polish.

## Privacy

Vireo collects nothing: no accounts, analytics or tracking. Read the full
[privacy policy](PRIVACY.md).

## Feedback

Found a bug or have an idea? [Open an issue](../../issues/new) on GitHub, or email
[hello@705lab.ca](mailto:hello@705lab.ca) if you don't have a GitHub
account.

---

<p align="center">
  <img src="assets/VireoIcon.svg" alt="" width="28" height="28"><br>
  Developed in Canada 🍁 by <a href="https://705lab.ca"><strong>705lab.</strong></a>
</p>
