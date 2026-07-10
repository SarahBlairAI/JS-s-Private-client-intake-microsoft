# Jamie Tso's private-client-intake skill

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) and a [Copilot Cowork skill](https://www.microsoft.com/en-us/microsoft-365/blog/2026/03/09/copilot-cowork-a-new-way-of-getting-work-done/?msockid=301c87de7aa8680b004c90837bfd699a) for Scottish private-client wills & power of attorney intake.

It runs on **Claude** (Code, Web, and Cowork desktop) and on **Microsoft Copilot Cowork**.

It turns a client meeting — written notes/script or an audio/video recording — into a complete first-draft document pack, drafted in your firm's own house style:

1. **File note** — a structured attendance note
2. **Will** — a Scottish will (Succession (Scotland) Act 2016 context)
3. **Power of Attorney** — combined Continuing (financial) & Welfare POA (Adults with Incapacity (Scotland) Act 2000; OPG Scotland registration)
4. **Covering letter + Terms of Business** — the client-facing wrapper

On first run it interviews you for the firm's house templates (will, POA, covering letter, terms of business, file-note style) and reuses them on every later matter. Where instructions are silent it inserts marked drafting notes rather than inventing terms, and every output carries a **DRAFT — for solicitor review** banner.

---

## ⚠️ Data protection notice — read before processing client data

This skill sends the meeting content and instructions you give it to the AI model behind whichever platform you run it on. **Where that processing happens differs by platform** — and for a firm handling client personal data under solicitors' confidentiality and UK GDPR, that difference matters.

### Claude / Anthropic models (Claude Code, Claude Web, Claude Cowork desktop)

By default, Anthropic routes and processes requests **outside the UK/EU — primarily in the United States**, and stores data in the US. Cross-border transfers rely on **Standard Contractual Clauses** and Anthropic's **UK International Data Transfer Addendum**, not on UK/EU data residency. In-region (EU/UK) processing is only available through specific enterprise cloud deployments (e.g. AWS Bedrock or Google Vertex EU regions) and is rolling out during 2026. **Treat direct Claude use as processing outwith the EU** unless you have explicitly configured a regional deployment.

**Reference materials:**
- Anthropic — Where are your servers located? Do you host on EU servers?: https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located-do-you-host-your-models-on-eu-servers
- Anthropic — Regional compliance & data residency: https://claude.com/regional-compliance
- Anthropic Trust Center: https://trust.anthropic.com/

### Microsoft Copilot Cowork

When run through Microsoft 365 Copilot, processing is governed by **Microsoft's Enterprise Data Protection** (Microsoft's enterprise "shield"). The Microsoft-hosted Copilot model (GPT-5.5 or 5.6) is processed **primarily in your tenant's main region** and, for a UK/EU tenant, kept within the **EU Data Boundary**; your content is not used to train foundation models.

> ⚠️ **Important caveat for UK/EU firms.**  **Anthropic/Claude models **, are **currently excluded from the EU Data Boundary** and are **off by default for UK and EU tenants**. If you need in-region processing, keep Cowork on the Microsoft-hosted model GPT 5.5 and do not enable the Anthropic models toggle.

**Reference materials:**
- Microsoft — Data Residency for Microsoft 365 Copilot and Copilot Chat: https://learn.microsoft.com/en-us/microsoft-365/enterprise/m365-dr-service-copilot
- Microsoft — Anthropic models in Microsoft Online Services (EU Data Boundary exclusion): https://learn.microsoft.com/en-us/microsoft-365/copilot/connect-to-ai-subprocessor

> **This is not legal or data-protection advice.** A firm processing client personal data should complete its own DPIA and confirm the current processing location and contractual position with its DPO before using any AI tool on live matters. Regional availability changes frequently — verify against the links above.

---

## Install — Claude (Code · Web · Cowork desktop)

> Runs on Anthropic's Claude models. See the **Data protection notice** above.

### Claude Code

Copy the skill folder into your skills directory:

```bash
git clone https://github.com/jamietso/private-client-intake.git
cp -R private-client-intake/private-client-intake ~/.claude/skills/
```

### Claude Web (claude.ai / API)

Zip the inner `private-client-intake/` folder and upload it as a skill (or rename the zip to `.skill`).

### Claude Cowork (desktop)

The Claude Cowork desktop app loads personal skills the same way. Add the de-nested `private-client-intake/` folder (the one containing `SKILL.md` — see the warning in the next section) to the app's skills folder, or import it in-app and confirm it appears as a skill. Start a fresh session so it loads.

---

## Install — Microsoft Copilot Cowork

> Runs under **Microsoft Enterprise Data Protection**. See the **Data protection notice** above.

**Step 1 — Download the skill from GitHub**

- **Download ZIP (no tools needed):** go to **https://github.com/jamietso/private-client-intake**, click the green **Code** button ▸ **Download ZIP**, then unzip. You'll get a folder called `private-client-intake-main`.
- **Or clone with git:** `git clone https://github.com/jamietso/private-client-intake.git`

**Step 2 — Find the actual skill folder**

Inside the download, the **skill** is the inner folder that contains `SKILL.md` — not the outer wrapper:

```
private-client-intake-main/          ← outer wrapper from GitHub (ignore this level)
└── private-client-intake/           ← THIS is the skill (install this folder)
    ├── SKILL.md                      ← must sit at the top of the installed folder
    ├── references/
    ├── assets/
    └── house-templates/             ← your firm's precedents (see Step 4)
```

> ⚠️ **The most common install mistake.** GitHub's ZIP wraps everything in `private-client-intake-main`, so `SKILL.md` starts out **two levels deep**. Cowork only detects a skill when `SKILL.md` sits **directly inside** a folder in your skills directory. Lift the inner `private-client-intake/` folder up so the path ends in `…/skills/private-client-intake/SKILL.md`. If it lands as `…/skills/private-client-intake-main/private-client-intake/SKILL.md`, it will **not** register.

**Step 3 — Add it to Cowork**

- **Easiest — let Copilot install it:** in a Cowork chat, upload the `private-client-intake` folder (or the ZIP) and say *"Install this as a skill."* Copilot places it correctly and de-nests it for you.
- **Manual — via OneDrive:** your Cowork files live in OneDrive under **`Documents/Cowork`**. Copy the inner `private-client-intake` folder into your Cowork **skills** folder so it ends up as `Documents/Cowork/.claude/skills/private-client-intake/SKILL.md` — with `SKILL.md` directly inside (see the Step 2 warning).

**Step 4 — Add your firm's house templates (recommended)**

The skill drafts in **your firm's** house style. It looks for a `house-templates/` folder containing your precedents:

| File | What it is |
|------|------------|
| `will` | Your will style / precedent |
| `poa` | Your Continuing & Welfare POA style |
| `covering-letter` | Your client covering-letter style |
| `terms-of-business` | Your terms of business / engagement letter |
| `file-note` | Your attendance-note style (optional) |
| `firm-profile` | Firm name, address, fees, OPG fee, supervising solicitor, storage |

For Cowork, keep `house-templates/` **inside the skill folder** so it persists across sessions. Any common format works (`.docx`, `.md`, `.txt`, `.pdf`). If templates are missing, the first run runs a short **cold-start interview** to collect them, and otherwise falls back to generic Scottish precedents.

> The repo ships with a **fictitious demo firm ("Kincaid Ross LLP")** so you can see the pipeline run end-to-end. Replace these with your real templates before using it on live matters.

**Step 5 — Verify it's installed**

Skills load when a session starts, so **open a new Cowork session**, then type `/private-client-intake`. If the command appears, it's installed. You can also just describe a matter (see below) and it will trigger automatically.

**Cost**

A single run produces the full five-document pack. In typical use it costs **under £4** in model usage per matter (actual cost varies with meeting length and how many redraft cycles you run). Before rolling Cowork out, your firm should **enable a cost-management plan with spending limits** so usage stays controlled.

---

## Use

Upload or paste a client meeting (notes, a script, or a recording) and say something like:

> draft a will and POA from this meeting

or

> turn this attendance note into a will and power of attorney

A bundled sample meeting (`assets/examples/sample-meeting-script.md`) lets you run the full pipeline end-to-end as a demo. The skill produces the five documents as separate Word files (`.docx`), each named with the client's surname, plus a consolidated **Points to check** list of every gap it flagged.

---

## Scope and disclaimer

Designed for **Scotland** — Scottish succession law (legal rights, executors-nominate, Requirements of Writing (Scotland) Act 1995) and the Scottish OPG regime. **Do not use for England & Wales LPAs.**

All outputs are **first drafts for a qualified solicitor to review**. Nothing here is legal advice, and the skill is no substitute for the solicitor's own judgement on capacity, undue influence, tax, or the client's circumstances.

---

## License

MIT — see [LICENSE](LICENSE).
## License

MIT — see [LICENSE](LICENSE).
