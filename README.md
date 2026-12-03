<div align="center">

# ARTEX

AI Autonomous Penetration Testing System (Go backend + Next.js frontend)

<p>
  <a href="https://www.chainreactors.ai" target="_blank" rel="noopener noreferrer">
    <img src="screenshots/chainreactors.png" alt="ChainReactors" height="45" />
  </a>
</p>

🌐 **Online Demo**: [https://artex-demo-ruoji6.vercel.app/](https://artex-demo-ruoji6.vercel.app/)

</div>

This repository is a fork of [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX) (via [RuoJi6/ARTEX](https://github.com/RuoJi6/ARTEX)), preserving the original commit history and AGPL-3.0 license. It is currently maintained under the ChainReactors organization. Release packages are available from this repository's Releases page. The Docker image is built and published via GitHub Actions.

---

## Acknowledgments

Mister Security Team  
Mingxi  
wowo

## Screenshot Preview

> Full interactive experience available in the [Online Demo](https://artex-demo-ruoji6.vercel.app/).

| Dashboard (Overview / Token Usage / Activity Stream) | Task List |
| :---: | :---: |
| ![Dashboard](screenshots/dashboard.png) | ![Tasks](screenshots/tasks.png) |

| Task · Execution Process (Sessions / Tool Calls) | Exploration Path |
| :---: | :---: |
| ![Execution](screenshots/sessions.png) | ![Graph](screenshots/graph.png) |

| Findings | Assets |
| :---: | :---: |
| ![Findings](screenshots/findings.png) | ![Assets](screenshots/assets.png) |

| Asset Coverage Graph (Force-directed layout · Tested highlight · Node collapse/expand) |
| :---: |
| ![Asset Coverage](screenshots/assets_test.png) |

| Traffic Recording | Human-in-the-loop Conversation |
| :---: | :---: |
| ![Traffic](screenshots/traffic.png) | ![Chat](screenshots/chat.png) |

| Agent Management | LLM Configuration |
| :---: | :---: |
| ![Agent](screenshots/agents.png) | ![LLM](screenshots/llm.png) |

| Interception Approval | Backend Logs |
| :---: | :---: |
| ![Intercept](screenshots/intercept.png) | ![Logs](screenshots/logs.png) |

---

## Approval Record Details

Global "Approval Records", in-task "Interception Approval", and approval cards in conversations all support expanding to view details. The display structure references the [AegisHook approval detail component](https://github.com/RuoJi6/AegisHook/blob/main/web/src/components/CallDetail.vue) while following ARTEX's components and theme.

## Asset Synchronization (ScopeSentry)

Supports direct synchronization of asset data from [ScopeSentry](https://github.com/Autumn-27/ScopeSentry), avoiding duplicate collection:

- On the **Asset Sync** page, enter the ScopeSentry address and API Key to connect the data source;
- Select targets and asset types to sync by **project** or **task** (domain / subdomain / IP / port / site / endpoint…);
- One-click import and merge according to company asset scope, directly entering ARTEX's asset graph for agent exploration.

---

## Deploy Your Own Online Demo (Automatically Updated with Official Releases)

The Demo only runs the `web/` frontend. When building, enable `NEXT_PUBLIC_MOCK=1`. It does not require Go, PostgreSQL, or model keys. The interface uses mock data and does not perform real scans.

Release pipeline: Official version packages, `SHA256SUMS`, and Docker images are all successfully published → `release.yml`'s `demo` job calls `demo.yml` → checks out the commit of that version tag → builds the Mock frontend → deploys to Vercel's fixed production domain. Regular main pushes, tag-only creation, failed releases, drafts, and pre-releases will not update the Demo. Demonstration data for new version features still needs to be maintained by maintainers in `web/src/lib/mock/`.

### Initial Vercel Configuration

1. Create an empty project in your own Vercel account and set a name (e.g., `artex-demo-ruoji6`). Keep **Git unconnected** to avoid automatic deployment on every commit. `web/vercel.json` also disables Git auto-deployment.
2. In **Settings → Build and Deployment**, select **Next.js**, Node.js **22.x**. Installation command can be overridden to `npm ci`, build command is `npm run build`, Output Directory remains default. **Leave Root Directory empty**: this workflow calls the Vercel CLI from the checked-out `web/` directory and cannot have another `web` layer.
3. In the project's **Environment Variables**, add `NEXT_PUBLIC_MOCK=1`, at least applied to **Production**. Do not set `NEXT_EXPORT=1`, and do not fill in database connections or model keys.
4. In project **Settings → General**, copy the **Project ID**; in the team **Settings → General**, copy the **Team ID** (corresponding to `VERCEL_ORG_ID`). Confirm that **Domains** has the production domain you plan to use.
5. In Vercel **Account Settings → Tokens**, create a deployment Token, select the team where the project is located, and set an appropriate validity period. Save it directly to the GitHub repository **Settings → Secrets and variables → Actions → Secrets**, named `VERCEL_TOKEN`. Do not write the token into the repository, README, or chat; update this Secret after expiration.

Add the following in the **Variables** on the same GitHub settings page:

| Variable | Value |
| --- | --- |
| `VERCEL_ORG_ID` | Vercel Team ID |
| `VERCEL_PROJECT_ID` | Vercel Project ID |
| `DEMO_URL` | Fixed public production URL, including `https://`, e.g., `https://artex-demo-ruoji6.vercel.app` |

---

## License and Disclaimer

### Open Source License

This project is forked from [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX), retaining the original commit history and upstream copyright attribution, and is currently maintained by [ChainReactors](https://www.chainreactors.ai). This project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)** for personal learning and educational research scenarios. The full terms are in the [LICENSE](LICENSE) file in the root directory of the repository.

This means anyone can freely use, modify, and distribute this project, but **derivative works must also be open-sourced under AGPL-3.0**; in particular, **if you modify this project and provide it to users over a network (such as deploying it as an online service), you must also make the corresponding complete source code available to those users**.

**Commercial Use and Cooperation**: If you wish to use this project in a commercial or closed-source environment without being subject to the AGPL-3.0 open-source obligations, please contact [business@chainreactors.ai](mailto:business@chainreactors.ai) for a commercial license or to discuss cooperation.

**Contribution Statement**: Submitting a Pull Request indicates that you agree that your contribution can be used under both AGPL-3.0 and this project's commercial license.

**ARTEX (forked from [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX)), maintained by [ChainReactors](https://www.chainreactors.ai)**

> ⚠️ **Important Note**: The open source license itself does not restrict the purpose of using the software. The following "Usage Restrictions" and "Disclaimer" are additional agreements and solemn statements by the authors to users. Please be sure to comply.

**ARTEX is only for personal learning, code research, and local technical verification, and must not be used to conduct actual tests on any online systems or websites.**

### Permitted Use

- Can only be used for **reading, learning, and researching the source code of this project**, as well as conducting technical principle verification in a **local isolated environment**;
- Suitable for non-offensive purposes such as personal learning, academic research, and code review.

### Prohibited Activities

- **It is strictly forbidden to use this tool to scan, probe, exploit, or attack any website, online service, or networked system** (whether authorized or not, whether it is your own asset);
- It is strictly forbidden to use this tool for any actual penetration testing, attack-defense confrontation, or production environment;
- It is strictly forbidden to use this tool for illegal intrusion, data theft, ransomware, denial of service, or any destructive or criminal activities;
- It is strictly forbidden to use this tool to engage in activities that violate the laws and regulations of your country/region.

### Compliance Responsibility

Users must comply with all laws and regulations of their country/region regarding network security, data protection, and computer crime (in mainland China, including but not limited to the Cybersecurity Law, Data Security Law, Personal Information Protection Law, and relevant judicial interpretations). **All legal responsibilities and consequences arising from the use of this tool shall be borne by the user.**

### Disclaimer

This project is provided on an "AS IS" basis without any express or implied warranties. The authors and contributors are not responsible for any direct or indirect losses, data loss, system damage, or legal disputes caused by the use of this tool (regardless of whether the usage is appropriate). **By downloading, installing, or using this project, you indicate that you have read, understood, and agreed to all the above terms.**

---

## Task Intelligence

In **System Configuration → Task Intelligence**, enable **Agent Automatic Recording** to centrally view credentials, important clues, and sensitive data in the "Task Intelligence" section of the task details. This switch is off by default; when off, intelligence tools, additional fields, or prompts are not injected into the Agent, no additional summary Agent is started, and existing records can still be viewed. Enabling it will increase the Token consumption of prompts and reports, and takes effect for subsequent Agent executions; sessions already running may still retain old tool descriptions, and the server will immediately reject new intelligence after being turned off.

Workers can call `record_intelligence`, or attach an `intelligence` array in the single/batch facts of `record_fact` to submit together. The service `auth` submitted by `insert_assets` this time is automatically registered as unverified credentials to avoid duplicate reporting. Tasks and execution nodes are bound by the system, and records require real source evidence; obtaining credentials does not equal successful login.

The page supports classification, title/reporter search, status filtering, pagination, status updates, and source viewing. The body and source evidence of credentials and sensitive data are directly displayed in the list and details without additional clicks. Records directly associated with tasks are marked as inherited and read-only; after selecting an asset on the asset page, click "Associate Intelligence" to view the same record. Intelligence is archived, restored, and deleted with the task; the new archive format is v4, and reading of v1–v3 is still supported. This feature does not automatically extract historical sessions.

