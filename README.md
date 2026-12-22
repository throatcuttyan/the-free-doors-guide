# The Free Doors: How Regular People Run Real Quantum Tests and Real AI — No Degree, No Money

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25544522.svg)](https://doi.org/10.5281/zenodo.25544522)

**Published by Shane Jay, MIT license**

---

## The point of this guide

There are machines in this world that most people assume are locked away from them: quantum computers, the big graphics processors that train artificial intelligence, the serious hardware behind the headlines. The assumption is wrong. The companies that build those machines keep a set of doors standing open — free accounts, free minutes, free hours — and anybody with an email address can walk through them. No degree. No lab coat. No credit card in most cases, and where a card *is* asked for, this guide says so in plain words so the choice is yours.

This is not a loophole. These free tiers are published offers, put there on purpose by the companies themselves. This guide just gathers them in one place, in the order that gives you the most power first, and tells you honestly what each one gives, what each one asks, and where the catches are.

Every company named here built something real, and every one of them is credited by name in the credits section at the end. They made the doors. This guide just hands you the map.

A note on honesty: every offer below was checked against the provider's own official pages on December 22, 2026. Free tiers change. Where a number could not be confirmed on an official page, this guide says so instead of guessing.

---

## The doors, in order

### Door 1 — IBM Quantum

**What it is:** IBM's quantum computing platform — real quantum processors, the big refrigerator-cold machines you have seen in photographs, reachable from your browser.

**What you get free:** Up to **10 minutes of run time on real quantum hardware every 28 days**, on the free Open Plan. That may sound small. It is not. A single test run usually takes seconds of machine time, so ten minutes is dozens of real experiments a month.

**The big bonus:** IBM is running a promotion for active free users — **180 extra minutes of quantum run time, to use over 12 months**, at any pace you like. To qualify you need two things: a full (non-trial) account, and at least **20 minutes of run time used within a 12-month period**. Since the free plan hands you 10 minutes every 28 days, about two months of ordinary experimenting gets you past 20 — then watch your signed-in dashboard for the opt-in offer and take it. IBM also recently opened one of its best machines, called Kingston, to free-plan users.

**What sign-up asks for:** An email address and a password (an "IBMid"). **No credit card.**

**Sign up here:** https://quantum.cloud.ibm.com

**First thing to try:** The walkthrough later in this guide — your first real quantum test — is written for this door.

---

### Door 2 — IQM Resonance

**What it is:** IQM is a European company that builds superconducting quantum computers. Resonance is their cloud front door.

**What you get free:** The free **Starter tier gives up to 30 credits per month** on selected IQM quantum machines, based on availability. The credits renew every month.

**What sign-up asks for:** An account on their site. No credit card was mentioned anywhere on their official product page when this guide was checked.

**Sign up here:** https://iqm.tech/products/iqm-resonance/

**First thing to try:** Run the same small test you ran at Door 1, here. Two different companies' machines answering the same question is how you learn what is real and what is one machine's quirk.

---

### Door 3 — Quandela Cloud

**What it is:** Quandela, a French company, builds quantum computers that work with light — single particles of light, called photons, instead of superconducting circuits. It is a genuinely different technology from Doors 1 and 2.

**What you get free:** Quandela runs what they call a freemium model. **One free account** opens their Training Center (lessons), the Cloud platform, and their community. Their programming toolkit, Perceval, is open source and free forever, including simulators that run on your own computer. One honest caution: Quandela does not publish an exact free allowance for time on their real light-based machines, so treat any real-machine time as a bonus rather than a promise.

**What sign-up asks for:** An account on their cloud site, then a user token from your account page to run jobs. No credit card was mentioned anywhere on their official pages.

**Sign up here:** https://cloud.quandela.com

**First thing to try:** Work through the Training Center lessons. They were written for people starting from zero, and the light-based approach will make the ideas from Door 1 click in a new way.

---

### Door 4 — Kaggle

**What it is:** Kaggle is Google's platform for data science and AI practice — part classroom, part workshop, part competition hall. Its free notebooks come with real graphics processors (GPUs), the hardware AI runs on.

**What you get free:** **30 hours of GPU time every week**, renewing forever. The current free machines carry two NVIDIA T4 graphics cards. A single work session can run up to 12 hours. Thirty hours a week is more computing than most university students ever touch.

**What sign-up asks for:** A Google account or email sign-up, plus **phone verification** (a code texted to your phone) to unlock the GPUs. **No credit card.**

**Sign up here:** https://www.kaggle.com

**First thing to try:** Open a notebook, turn on the GPU in the settings, and run one of the beginner AI tutorials. Your first job is just to feel how fast a real GPU chews through work your laptop would crawl on.

---

### Door 5 — Google Colab

**What it is:** Google Colab is a notebook that runs on Google's machines, right in your browser. It is the quickest door on this list — if you have a Google account, you are already standing in front of it.

**What you get free:** Access to GPUs (and sometimes TPUs, Google's own AI chips) in hosted notebooks. Honest catch: **Google deliberately does not publish the free limits.** In practice you usually get a T4-class graphics card, sessions can run up to 12 hours, and the machine disappears when it sits idle. Nothing is guaranteed — think of this door as generous but weather-dependent.

**What sign-up asks for:** A Google account. **No credit card, no phone verification.**

**Sign up here:** https://colab.research.google.com

**First thing to try:** Use Colab as your overflow bench. When Kaggle's weekly hours run out, or you just want to test an idea in two minutes, this is the door.

---

### Door 6 — Lightning AI

**What it is:** Lightning AI gives you a persistent online workspace — a "Studio" — that keeps your files and setup between visits, instead of vanishing when a session ends.

**What you get free:** **One free CPU Studio that runs around the clock** (it needs a restart every 4 hours), with **50 GB of storage that stays put**, for up to 2 people. Their pricing page says plainly: **"No credit card."** One honest caution: Lightning sometimes gives free-plan users starter GPU credits, but the amount could not be confirmed on their official pages — so count the free CPU workspace as the sure thing and treat any GPU credits that appear as a bonus.

**What sign-up asks for:** Email or Google sign-up, plus a **phone number** (they say it is to prevent abuse). **No credit card.**

**Sign up here:** https://lightning.ai/pricing (choose "Get started free")

**First thing to try:** Set up your Studio as your home base — the place your notes, code, and half-finished experiments live, so every other door's work has somewhere to come back to.

---

### Door 7 — Hugging Face (ZeroGPU)

**What it is:** Hugging Face is the world's public library of AI models — hundreds of thousands of them, free to download. ZeroGPU is their way of lending you a serious graphics card inside that library.

**What you get free:** **5 minutes of GPU time per day** on a signed-in free account. Five minutes sounds tiny — until you hear the hardware: an **NVIDIA RTX Pro 6000 Blackwell with 48 GB of memory**, a top-shelf professional card. Five minutes a day on a card like that is perfect for short, heavy jobs: run a big model once, properly, instead of a small model badly. Once your account is over 30 days old with a verified email, you can also host up to 2 small AI demos of your own on ZeroGPU for free.

**What sign-up asks for:** A free account with a verified email address. **No credit card.**

**Sign up here:** https://huggingface.co

**First thing to try:** Find a ZeroGPU-powered demo Space for a model you are curious about and run it. Then browse the model library itself — knowing what already exists, free, is half of learning AI.

---

### Door 8 — Microsoft Azure Quantum (read this one carefully)

**What it is:** Microsoft's quantum platform, and the biggest single pot of free quantum hardware on this list.

**What you get free:** **$500 of Azure Quantum Credits for each participating hardware company** — IonQ, Quantinuum, Rigetti, and Pasqal — given automatically to first-time users when they create their first quantum workspace. That is potentially around **$2,000 of real quantum hardware time**, including time on Quantinuum's machines, some of the most accurate quantum computers anywhere. The credits must be used within **6 months**. Two simulators (IonQ's and Rigetti's) are free to use without burning credits, and the Q# playground at quantum.microsoft.com needs no account at all.

**What sign-up asks for — the honest catch:** ⚠️ **A credit or debit card is required.** Not prepaid — a real card, plus a phone number, used for identity verification (expect a temporary hold of about $1 that reverses). The free credits also sit on what Microsoft calls a pay-as-you-go subscription, meaning the card on file becomes the payment method if you ever go past the free amounts, and tiny storage charges for job data can apply. None of that makes it a bad door. It makes it a **decision**. Every other door in this guide can be opened with no card at all. This one cannot, and nobody should walk through it by accident.

**Sign up here:** https://azure.microsoft.com/free/ — then create a workspace at https://portal.azure.com

**First thing to try:** Nothing, until you have decided about the card. If you decide yes, start with the free simulators inside Azure before spending a single credit.

---

## Your first quantum test (Door 1, step by step)

You do not need to understand quantum physics to run a real quantum test. You need about fifteen minutes and the free IBM account from Door 1. Here is the whole thing, in plain words.

**First, three words, translated:**

- A **circuit** is a recipe: a short list of steps you apply to a quantum bit (a *qubit*). "Flip it into a coin-spin. Then measure it." That is a circuit.
- **Shots** are repetitions. A quantum answer is not a single fact, it is odds — so you run the same recipe many times (say, 1,000 shots) and count how the answers fall, the way you would flip a coin a thousand times to prove it is fair.
- **Fidelity** is accuracy: how close the machine's answer came to the perfect answer. Think of it as a batting average for correctness. 1.0 is perfect. Real machines score less, and watching *how much less* is most of what quantum testing is.

**The test — a quantum coin flip, then a linked pair:**

1. Sign in at https://quantum.cloud.ibm.com and open the platform. IBM offers a visual circuit builder (the Composer) and notebooks; the Composer is the friendlier first step.
2. Build the smallest circuit there is: one qubit, one step that puts it into *superposition* — the quantum coin-spin, where it is not 0 or 1 but a genuine blend of both — then a measurement step.
3. Set the run to **1,000 shots** and send it to a **real machine** (not the simulator — the whole point is touching real hardware). Your job joins a queue with jobs from universities and companies. That is normal. Wait your turn like everybody else, because in that queue, you *are* everybody else.
4. Read the results. You will get counts, roughly **500 zeros and 500 ones**. A classical coin-flip program imitates this easily, so do not celebrate yet — the next step is the one no ordinary computer can fake.
5. Now build a two-qubit circuit that **entangles** the pair — links them so they behave as one system — and measure both, another 1,000 shots. The results come back **00 and 11, roughly half and half — and almost never 01 or 10.** Two coins, flipped separately, landing the same way every single time. There is no classical trick that does this. You just ran the experiment that sits underneath quantum teleportation, quantum networks, and the entire field — on a free account, from your couch.
6. Write down what you got: the machine's name, the date, the counts. Congratulations — that is a lab notebook. That is what researchers do. Because that is what you are doing.

**Then spend your minutes wisely:** try the same entangled-pair test at Door 2 (IQM) and compare. Same recipe, different machine, slightly different numbers. That comparison — *how close did each machine come to the perfect 50/50, never-mixed result* — is a fidelity measurement, and it is real quantum benchmarking. People get hired for doing carefully what you just did casually.

---

## Rules that keep it free

1. **Never enter a card unless YOU decide to.** Of every door in this guide, only Azure Quantum requires one. If any sign-up page anywhere asks for a card you were not expecting, close the tab. A free door that suddenly wants your card is the wrong door, or the wrong day.
2. **Free tiers have clocks. Learn each clock before you need it.** IBM's free minutes refresh every 28 days, and the 180 bonus minutes expire 12 months after you claim them. Azure's credits die at 6 months. IQM's credits renew monthly — use them or lose that month's. Kaggle's 30 hours reset every week. Hugging Face's 5 minutes reset every day. Put the ones you care about on your calendar.
3. **Simulate first, spend minutes last.** Simulators — programs that imitate a quantum computer on your own machine — are free and unlimited: Qiskit Aer (IBM's), Amazon Braket's local simulator, and Perceval (Quandela's) all cost nothing, forever. Design your test there, break it there, fix it there. Only when it runs perfectly in simulation do you spend real hardware minutes on the final proof. This one habit is the difference between people who burn their free tier in a weekend and people who publish results on it.
4. **One person, one account.** Some free tiers (Colab says this outright) forbid using multiple accounts to dodge limits. Do not. Getting banned from a free door helps nobody, and the honest amounts are enough.
5. **Watch your dashboard.** Every platform here shows your usage. Check it the way you would check a fuel gauge. Surprises only happen to people who never look.

---

## Credits

Every door in this guide exists because a company built something hard and then chose to open part of it to everybody. Credit where it is due:

- **IBM** — IBM Quantum Open Plan and the 180-minute promotion (Door 1)
- **IQM** — IQM Resonance and its free Starter tier (Door 2)
- **Quandela** — Quandela Cloud, the Training Center, and the open-source Perceval framework (Door 3)
- **Kaggle** (a Google company) — free weekly GPU notebooks (Door 4)
- **Google** — Google Colab free tier (Door 5)
- **Lightning AI** — free Studios (Door 6)
- **Hugging Face** — the public model library and ZeroGPU (Door 7)
- **Microsoft** — Azure Quantum and the Azure Quantum Credits program (Door 8)
- **Amazon** — the Braket local simulator, one of the free simulators named in the rules section

The machines are theirs. The doors are open to everyone. What you build on the other side of them is yours.

*Offers verified against official provider pages on December 22, 2026. Free tiers change — if a door has moved, the provider's own page is the final word.*
