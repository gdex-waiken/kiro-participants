# kiro-participants: the hands-on kit

Your material for the **Sweetmag AWS Kiro Training** (Wednesday 9 December 2026, 9:30 AM – 1:30 PM GMT+8).

You build the backend for **Lumen Ideas**, the staff idea portal of Velox Group, a fictional logistics company in Malaysia. Staff submit improvement ideas, browse them and, later, vote. Everything runs **locally**: no cloud account, no database, no Docker.

**The step-by-step guide, with every prompt ready to copy:** https://kiro-workshop-gdxchange.vercel.app

## Get it

```powershell
cd $HOME
git clone https://github.com/gdex-waiken/kiro-participants.git
cd kiro-participants\spec-driven
python check_ideas.py
```

No Git? On GitHub click **Code → Download ZIP** and unzip it in your home folder.

**Green when** the checker says **Cannot reach http://127.0.0.1:8000 … Is the service running?** That's right: you build the service later.

## What's in it

```
kiro-participants/
├── Pre-Workshop-Checklist.md   # do this before the day
├── AI-DLC-Cheat-Sheet.md       # one-page map: stages, gates, rules
├── spec-driven/                # Hands-on 1 · Spec: open THIS folder in Kiro
│   ├── .kiro/steering/         # product, tech and structure rules
│   ├── Lumen-Ideas-Client-Brief.docx   # the client's brief: business needs only
│   ├── ticket.md               # the two features, with acceptance criteria
│   ├── api-contract.md         # the API the app team already built against
│   ├── technical-environment.md   # platform standards and what is prohibited
│   ├── sample-data/            # staff, categories and the answer keys
│   └── check_ideas.py          # replays the answer key against your service
└── ai-dlc/                     # Hands-on 2 and 3 · AI-DLC: open THIS folder in Kiro
    ├── vision-document.md, stakeholder-notes.md, team-log.md
    ├── ticket.md, api-contract.md, technical-environment.md
    ├── traceability-worksheet.md
    ├── sample-data/
    └── check_ideas.py
```

Open `spec-driven/` or `ai-dlc/` in Kiro (**File → Open Folder**), not the whole `kiro-participants` folder, so Kiro reads only that exercise.
