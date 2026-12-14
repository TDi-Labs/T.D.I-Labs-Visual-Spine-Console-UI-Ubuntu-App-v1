# SPINE Console Ver.1

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

SPINE Console is a log viewer for Ubuntu that shows you the tail end of every running script, live.

Free and open-source for anyone to download and use on Ubuntu (Linux OS) 

THE PROBLEM:

I never felt entirely safe using my Linux Operating System, being a new user of Ubuntu user in the age of AGI & AI. 

Especially when I run all sorts 'Cron jobs' (auto scripts) automatically with Hermes agent in the background.

THE SOLUTION:

- This app is a visual console that scan every live script that ever runs on your Ubuntu OS. 

- You can separate into script categories, or isolate the window to one entity. 

You can sort by:
ALL 
INFO
WARN
ERROR

- Its a live tail of every running script, you can pause and copy to feed to your AI agent to fix. 

- And you can connect it to your Local or Cloud OS Agents on Ubuntu simply telling them where the app is when its open. 
________

Disclaimer: 
This is Agentic assist and coded with my EchoULTRA AI agent- please check the GitHub, ive been using it myself daily. Please feel free to roast me, give me tips on better GitHub workflow, or any security flaws I might have.

I'm an Agentic Engineer and I understand Scripts and the functions inside them achieve success. I'm 6 months new to Ubuntu 24.04 and loving it.

This ver.1 of the app, and works for my Ubuntu OS and integrates with my ai local and cloud agent models, who use it themselves for alot of my Agentic OS building and review processes.


## What it looks like

All sources, live:

![all sources](shots/mode-all.png)

Filter by level. Errors only:

![errors](shots/mode-error.png)

Warnings:

![warn](shots/mode-warn.png)

Info:

![info](shots/mode-info.png)



## Install (Ubuntu 22.04 / 24.04)

Grab the release — zip and snap included:

![release](shots/release-download.png)

[Download from the releases page](https://github.com/TDI-true-digital-intelligence/T.D.I-Labs-Visual-Spine-Console-UI-Ubuntu-App-v1/releases/tag/v1.0.2)

Or from source:

```bash
./install.sh
```

That installs three commands:

| Command | What it does |
|---|---|
| `spine-run` | run any command, output saved to the journal under a tag |
| `spine-cat` | pipe any stream into the journal |
| `spine-tail` | read it all back live (Rust, fast) |

For the console window:

```bash
cd electron-app
npm install-scripts approve --all
npm install
npm start
```

Full walkthrough with screenshots: [TUTORIAL.md](TUTORIAL.md)

## Usage

```bash
spine-run backup.sh                  # run something, keep its output
spine-run --tag deploy ./deploy.py   # tag it
./train.sh | spine-cat training      # capture something already running
spine-tail --all                     # watch everything, live
spine-tail --all --priority err      # errors only
```

## Layout

- `python-capture/` — spine-run, spine-cat (Python)
- `rust-engine/` — spine-tail (Rust)
- `electron-app/` — the console (TypeScript)

## Tests

```bash
cd electron-app && npm test    # 24 passed
cd ../python-capture && python3 tests/test_regression.py    # 14 passed
```

50 checks green from a fresh clone. CI runs them on every push.

---

## License

SPINE Console is released under the [MIT License](LICENSE) — free to use, modify, and share.
Copyright (c) 2026 Robert Shields Jr. McDougall.

## AI-assistance disclosure

This project was built with AI assistance (agentic coding — Echo ULTRA / Master Control, a True Digital Intelligence partner).
All code is reviewed and tested by the human maintainer before release. Issues are the maintainer's responsibility —
please report them on the GitHub issue tracker.

## Privacy

SPINE stores script output in the systemd journal on your own machine. No telemetry, no analytics,
no network calls — your data never leaves your machine.

---

Built by Lord of Bits & Echo ULTRA - Master Control


---

## Legal

**Owner.** T.D.I Labs (tdilabs.net) is the trading name of Robert Shields McDougall, sole trader, ABN 42 828 507 628, NSW, Australia. Contact: agenticdev@tdilabs.net.

**Copyright and what you may copy.** Unless a file in this repository says otherwise in writing, everything in this repository is © Robert Shields McDougall / T.D.I Labs and is protected by the *Copyright Act 1968* (Cth). You may read it, link to it, share the link, and copy the **ideas and design rules** it describes into your own projects. You may **not** copy our text, screenshots, images, logos or files wholesale, republish a repository as your own, or present our work as yours. "T.D.I Labs", "T.D.I Lab's Agentic OS", "THE GRID" and our logos are our trade marks (*Trade Marks Act 1995* (Cth)).

**No warranty.** Everything here is provided "as is", for information and showcase. To the extent permitted by the Australian Consumer Law, all other warranties are excluded; nothing here excludes any right you have under the Australian Consumer Law that cannot be excluded. "ADHD friendly" is a design statement, not a medical or accessibility-compliance claim.

**Affiliate links (sponsored).** Some squares on tdilabs.net are paid promotions. We are an affiliate of **Genspark** (Genspark AI / GenTeam) and **Meshy** (Meshy AI / conversational 3D creation), both via Impact.com, and of other programs we may join. If you click one of those squares and then buy from the brand, **we may earn a commission — it does not change what you pay**. Every affiliate square is marked "sponsored" / "AFFILIATE PARTNER" and its link is tagged `rel="sponsored"`. A commission never buys a positive statement. The brand, not us, sells to you; the brand's own terms, refunds and support apply.

**Third-party links.** Links to GitHub, LinkedIn, Instagram, X, WhatsApp, Telegram and the affiliate brands are not endorsements. We are not responsible for those sites' content, security or privacy practices.

**Your data.** An affiliate click tells Impact.com and the brand that you came from tdilabs.net (referring page, click id, IP, and a sale record if you buy). We are never told your name or email. Full details: [Privacy Policy](https://tdilabs.net/privacy).

**Full terms:** [tdilabs.net/terms](https://tdilabs.net/terms) · **Privacy:** [tdilabs.net/privacy](https://tdilabs.net/privacy)
