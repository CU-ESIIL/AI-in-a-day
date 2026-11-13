# GenAI Fundamentals (Module 1), section 4 "Overall genAI landscape": comments and resources

_Prepared 2026-11-11 for the Module 1 team, from the Module 3 side. It reviews section 4 of the Module 1 draft outline ("Module content draft"). Resources were found and checked on 2026-11-11 with AI-assisted web research. Each one was opened and its claims confirmed unless it is marked **unverified**. Re-check them before relying on them._

_Items marked ⚠ change often (model names, prices, data-use terms, eligibility). Give each one a date and re-verify it before each delivery._

**Yardstick for the comments**
- *Module 1's framing:* the technical basics of genAI, and responsible, efficient and critical use in research.
- *Workshop commitments:* an ecological audience; unequal access to AI; facilitated and self-study delivery; a free option always available; accountability for outputs.
- *What Module 3 ("Analysis and Verification of Results") expects learners to bring from Module 1:*
  - the layers **model / interface / harness / configuration** (one model can be reached through many apps);
  - the habits **checkpoint, brief, scope access**;
  - a share-safe checklist and a data card;
  - "free ≠ private" and cost literacy;
  - the interface comparison activity (covered in both modules, cross-referenced).

**Text Module 1 can reuse.** The Module 3 background document (`_unrendered/mod-03_comparison-and-outline.md`, the draft blocks "Models and where they run" and "Interfaces") contains two tables the team wrote:
- access routes: vendor / institutional / national / local;
- the interface spectrum, with "where code runs" and "watch out for".

They can be reused here. Their facts were last checked 2026-10-22.

---

## Comments on section 4

**Heading: "What tools are currently available and their differences"**
- A list of tools will be out of date within months. Teach instead the **dimensions that tell tools apart**:
  - where it runs;
  - how open it is;
  - how much it does on its own.
- Add one dated snapshot table that links to trackers (see "Keeping this section current").
- Learning outcome 4.4 asks learners to weigh "environment, scale, and purveyor". Three parts of that aren't yet covered by the bullets:
  - **model vs. product or interface:** for example, one model reached through a web chat, an IDE and a command-line agent;
  - **model size and scale;**
  - **cost and access:** free tiers, institutional tools, subscriptions, pay-per-token. This is central to the workshop's equity goal and to Module 3's access options.

  Consider adding these as bullets 4 and 5.

**1. Where information is processed: local, institutional, cloud**
- This serves learning outcome 4 ("Explain what AI does with data"). It is also the foundation for "what can I share?" and for Module 3's access options (institutional → GitHub Education → low-cost paid tier → free models through OpenCode).
- Suggestions:
  - **Split "cloud"** into *consumer* tiers and *enterprise or API* tiers. Their defaults for training on your data and for how long it is kept differ ("free ≠ private").
  - **Add national research infrastructure** (Jetstream2, NAIRR) as a fourth place.
  - **Separate where the model runs from where your files and code run.** For example, an IDE assistant runs tools on your laptop but sends context to a model in the cloud. Module 3 relies on learners understanding this.
  - **Keep local models optional.** Many learners' laptops can't run useful ones. Module 3 treats local models as a callout only.

**2. Open vs. closed**
- This serves learning outcome 6. Teach it as a **spectrum**:
  - *open source:* weights, code and information about the training data are all released;
  - *open weight:* only the weights are released;
  - *closed.*
- Two misconceptions to address directly:
  - **Open ≠ local ≠ private.** Open-weight models are often hosted in someone else's cloud. Module 3's free OpenCode models are an example.
  - **"Open-washing":** calling a model open when only the weights are released.
- For research, the main point is **reproducibility**. Vendors retire closed models or change them without notice. That's why Module 3 has learners record the model, version, provider and date.
- The capability gap between open and closed models is currently a few months. Cite it with a date.

**3. Chat vs. agentic**
- This serves learning outcome 4.1 ("what it can see and do, depending on your mode of interaction"). Teach it as a **spectrum**:
  - chat;
  - chat with tools (code execution, web search, connectors);
  - IDE assistant;
  - agent (desktop app or command line);
  - cloud or background agent.
- Use one definition throughout: *an agent runs tools in a loop to achieve a goal* (Willison).
- This is the conceptual set-up for Module 3's chat → IDE → command-line path. Module 1 covers the concepts and "what does it see and do?"; Module 3 does the hands-on work.
- Most of the security practice bullets below only arise once a tool can act (agents and connectors), so tie them to this bullet.

**Practices and approaches**
- **Identify security concerns (access to other accounts; data access).**
  - Frame this with the **lethal trifecta**: private data + untrusted content + a way to send data out. It explains why connecting email, Slack or GitHub raises the risk.
  - Module 3 puts this into practice with permission tiers and hooks. MCP connectors are an optional extension there.
- **Compare tradeoffs to choose a model and setting.**
  - A good synthesis activity, and it could *be* the comparison activity shared with Module 3.
  - Suggest a simple decision grid: data sensitivity, cost, capability, reproducibility, environmental footprint. Link it to section 3's EcoLogits activity and to Module 5. A draft is under "Proposed activity" below.
- **GenAI vs. internet search vs. a colleague.**
  - Valuable, but it may fit better in section 8 ("should I even use AI for this task?"), alongside Sarah's flowchart.
  - We found no decision aid written for researchers that includes "ask a colleague", so we would write that guidance ourselves.
- **Using version control.**
  - Module 1 should explain *why*: restore points, reviewing changes before accepting them, a record of what changed. It shouldn't teach *how*.
  - Git is a prerequisite for Module 3, and a candidate for a callout or its own module.
  - It sits oddly under "landscape". Consider a cross-module "habits" callout: checkpoint, brief, scope access.
- **Options for minimising security risks (sandboxing, VMs).**
  - Keep this at the level of concepts: what a sandbox is, why agents ask permission, and that **a container doesn't protect credentials you put inside it**.
  - Hands-on configuration belongs in Module 3 (permissions, hooks) and in callouts (dev containers).
  - We found no beginner-level explainer, so one would need to be written.
- **Data that absolutely cannot be accessed by AI** ("might not be as relevant to ecologists"). We'd suggest dropping that aside: this is very relevant to ecologists. Examples:
  - locations of sensitive species;
  - Indigenous data (CARE Principles);
  - human-subjects and survey data;
  - unpublished, collaborator or permit-restricted data;
  - confidential peer-review material, which NIH and NSF prohibit uploading to AI tools.

  Module 3 assumes Module 1 provides the share-safe checklist. The broader ethics stay in Module 5.

---

## Resources (ready to paste under section 4)

Key:
- **P** = point learners to it;
- **H** = harvest facts for our own content (with citation);
- **A** = the licence allows adapting the text (CC BY), with attribution;
- otherwise, link only.

### Across all bullets
- King, R. et al. 2026. [Ten simple rules for effective use of generative AI for code development in environmental science](https://doi.org/10.1371/journal.pcbi.1014627). *PLOS Computational Biology* 22(8): e1014627. CC BY; NCEAS authors.
  - Relevant rules: Rule 2 (choose a tool suited to the task: chat vs. agent platforms), Rule 4 (least access), Rule 7 (verify), Rule 8 (version-controlled decision logs).
  - It assumes the decision to use AI has already been made. **P/H/A**; also relevant to Module 3.
- Smith, G. R. et al. 2024. [Ten simple rules for using large language models in science, version 1.0](https://doi.org/10.1371/journal.pcbi.1011767). *PLOS Computational Biology*. CC BY. **P/H/A**.

### 1. Where information is processed
- *Local*
  - [Ollama FAQ](https://docs.ollama.com/faq): "We don't see your prompts or data when you run locally." Ollama now also offers **cloud models**, which can be switched off. This makes a useful teaching point: a local tool isn't always local. **H** ⚠
  - [LM Studio: offline operation](https://lmstudio.ai/docs/app/offline) and [system requirements](https://lmstudio.ai/docs/app/system-requirements) (16 GB+ RAM recommended). **P** ⚠
  - [intro-gpt: Ollama](https://tyson-swetnam.github.io/intro-gpt/ollama/), CC BY. Rules of thumb for memory needed by model size. **H/A** ⚠
- *Institutional and national*
  - [Jetstream2 Inference Service](https://docs.jetstream-cloud.org/inference-service/overview/) (page dated 2026-10-26). Details:
    - free with an NSF ACCESS account and uses no allocation credits;
    - processing stays at Indiana University, and prompts aren't used for training;
    - administrators can view interactions. **P** ⚠ (model list)
  - [NAIRR Pilot](https://nairrpilot.org/): US researchers and educators. It is moving to an NSF-awarded Operations Center (awarded 2026-09-01). **P** ⚠
  - Examples of university tools, each approved for specific classes of data:
    - [ASU CreateAI Builder](https://ai.asu.edu/ai-tools/createai-builder);
    - [Stanford AI Playground](https://uit.stanford.edu/aiplayground).

    **P** ⚠
  - [Clemson AI guidelines](https://clemson.edu/ai/guidelines/): a grid of data tiers × tool types. Restricted data may not go into any AI tool. **P**, or rebuild the idea as our own table.
- *Cloud: free ≠ private* (**H**, with dates ⚠)
  - [Anthropic consumer terms update](https://www.anthropic.com/news/updates-to-our-consumer-terms) (2025-08-28):
    - on Free, Pro and Max plans, users choose whether their chats train models;
    - chats are kept 5 years if training is on, 30 days if it is off;
    - commercial, education and API use is excluded.
  - [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961) (updated 2026-10-26):
    - some chats are reviewed by people and kept up to 3 years;
    - with activity saving off, chats are still kept for 72 hours.
  - [Google Workspace generative AI privacy hub](https://knowledge.workspace.google.com/admin/gemini/generative-ai-in-google-workspace-privacy-hub): its no-training statements **exclude Gemini for Education**.
  - OpenAI data controls: **unverified** (the pages blocked automated access). Check by hand before citing.

### 2. Open vs. closed
- *Definitions and how open "open" is*
  - Open Source Initiative, [Open Source AI Definition 1.0](https://opensource.org/ai/open-source-ai-definition) (2024). Open source requires releasing the code, the weights and information about the training data. CC BY. **H/A**
  - Liesenfeld, A. & Dingemanse, M. 2024. [Rethinking open source generative AI: open-washing and the EU AI Act](https://facctconference.org/static/papers24/facct24-120.pdf). FAccT '24. It finds that most "open" models are at best open-weight. CC BY-NC-ND, so **H**/cite only.
  - [European Open Source AI Index](https://osai-index.eu): a live scorecard of about 120 models on 14 dimensions. It suits an exercise: "How open is the model you use?" **P** ⚠
  - Stanford CRFM, [Foundation Model Transparency Index](https://crfm.stanford.edu/fmti/) (December 2025). Openness correlates with transparency but doesn't guarantee it. **H**
  - Ai2 [OLMo](https://allenai.org/olmo): a fully open example, releasing weights, data, code and checkpoints (Apache 2.0). **P**
  - Hugging Face, [Model cards](https://huggingface.co/docs/hub/model-cards): what to look for (intended use, limitations, training data, licence). **P**
- *Capability gap* ⚠
  - Epoch AI, [Open models lag state-of-the-art closed models by 4 months](https://epoch.ai/data-insights/open-closed-eci-gap) (2026-05-29). **H/P**
  - Stanford HAI, [AI Index 2026: Technical Performance](https://hai.stanford.edu/ai-index/2026-ai-index-report/technical-performance). **H**
- *Reproducibility*
  - Chen, L., Zaharia, M. & Zou, J. [How is ChatGPT's behavior changing over time?](https://arxiv.org/abs/2307.09009) (*Harvard Data Science Review*, 2024): GPT-4's accuracy on one task fell from 84% to 51% between March and June 2023. **H**
  - Model retirement pages:
    - [Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations), which states that "Researchers lose access to models for ongoing and comparative studies";
    - [OpenAI](https://developers.openai.com/api/docs/deprecations).

    **H**
  - Spirling, A. 2023. Why open-source generative AI models are an ethical way forward for science. *Nature* 616: 413. https://doi.org/10.1038/d41586-023-01295-4 (paywalled). **P**/cite
- *Existing open lessons*
  - The Carpentries Incubator, [Implications of generative AI](https://carpentries-incubator.github.io/genai-implications-novice/). CC BY. It has a short "What is open source AI?" section. **H/A**
  - The Southampton *AI Fundamentals for Researchers* lesson barely covers this topic. Section 4 would fill a gap.

### 3. Chat vs. agentic
- *Definitions*
  - Willison, S. 2025. ["I think 'agent' may finally have a widely enough agreed upon definition…"](https://simonwillison.net/2025/Sep/18/agents/): "An LLM agent runs tools in a loop to achieve a goal." **H** (quote)
  - Anthropic. 2024. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). It separates workflows (fixed steps) from agents (the model directs its own steps) and advises starting with the simplest option. **H**
- *Plain-language overview*
  - Mollick, E. [A guide to which AI to use in the agentic era](https://www.oneusefulthing.org/p/a-guide-to-which-ai-to-use-in-the) (2026-02-18).
  - Mollick, E. [An opinionated guide to which AI to use: Summer 2026 edition](https://www.oneusefulthing.org/p/an-opinionated-guide-to-which-ai-b22) (2026-07-23).

  Both cover model vs. app vs. harness, and chatting vs. delegating tasks. **P** ⚠
- *Evidence from ecology*
  - Brown, C. J. et al. 2026. [Automating ecological and fisheries modelling with agentic AI](https://doi.org/10.1111/faf.70079). *Fish and Fisheries*.
    - Agents ignored instructions and produced professionally formatted output with logical errors.
    - The authors recommend specification sheets, replicate runs and expert oversight.
    - Checked through the [author's summary](https://www.seascapemodels.org/posts/2026-03-28-agentic-AI-ecological-modelling/). **H**
- *Evidence on reliability*
  - METR, [Measuring AI ability to complete long tasks](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/) (2025). The length of tasks agents can complete has doubled roughly every 7 months; the tracker is no longer updated. **H** the concept only.
  - METR, [study of experienced open-source developers](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) (2025), with its [2026 update](https://metr.org/blog/2026-02-24-uplift-update/). Developers felt faster with AI but were measured slower. **H** both together, with their caveats.
- *Bridges to Module 3*
  - Brown, C. J. [AI Assistants for Scientific Coding](https://www.seascapemodels.org/AI-assistants-for-scientific-coding/): R, Positron, ecological data. **P**
  - Posit, [A brief and biased history of Posit data science agents](https://opensource.posit.co/blog/2026-06-11_history-of-posit-data-science-agents/) (2026-06-11). **P**
  - [Posit Assistant documentation](https://positron.posit.co/assistant.html). Posit Assistant replaced Positron Assistant and Databot in Positron 2026.07, so all modules should use the name "Posit Assistant". **P** ⚠

### Practices and approaches
- *Security: access to other accounts, data access*
  - Willison, S. 2025. [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). **P** (core framing)
  - Willison, S. 2023. [Prompt injection: what's the worst that can happen?](https://simonwillison.net/2023/Apr/14/worst-that-can-happen/): the email-assistant example. **H**
  - UK National Cyber Security Centre. 2025. [Prompt injection is not SQL injection (it may be worse)](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection). Prompt injection may never be fully fixed, so limit what the AI is allowed to do. **P**
  - OWASP, [Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/): LLM01 Prompt Injection, LLM02 Sensitive Information Disclosure, LLM06 Excessive Agency. CC BY-SA. **H**
  - NIST. 2024. [AI 600-1: Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1): risks including data privacy and information security. **H**
- *Compare tradeoffs to choose a model and setting* (all **P** ⚠; link to these rather than copy their figures)
  - [Artificial Analysis: open weights vs. proprietary](https://artificialanalysis.ai/models/open-source);
  - [Arena leaderboard](https://arena.ai/leaderboard);
  - [Epoch AI data hub](https://epoch.ai/data) (CC BY);
  - Mollick's guide (above).
- *GenAI vs. internet search vs. a colleague*
  - Tiulkanov, A. 2023. "Is it safe to use ChatGPT for your task?" flowchart, reproduced in UNESCO IESALC's *ChatGPT and artificial intelligence in higher education: quick start guide*. Content checked through [Royal Roads University Library](https://libguides.royalroads.ca/chatgpt/risks). Its questions:
    - Does it matter if the output is true?
    - Can you verify it?
    - Will you take responsibility?

    **H** the logic and redraw it with attribution. Its **licence is unverified**, and it dates from 2023.
  - [VCU Libraries: AI errors](https://guides.library.vcu.edu/ai/errors): check that AI-supplied citations exist and support the claim. Use search for real sources. **H**
  - Sarah Elmendorf's AI flowchart (internal; already linked in section 8).
- *Using version control*
  - Software Carpentry, [Version control with Git](https://swcarpentry.github.io/git-novice/). CC BY. **P**
  - Bryan, J. et al. [Happy Git and GitHub for the useR](https://happygitwithr.com/). CC BY-NC. **P**
  - Perez-Riverol, Y. et al. 2016. [Ten simple rules for taking advantage of Git and GitHub](https://doi.org/10.1371/journal.pcbi.1004947). *PLOS Computational Biology*. CC BY. **P**
  - Hopper, T. [Enough Git to supervise your AI coding agent](https://pydevtools.com/handbook/explanation/enough-git-to-supervise-your-ai-coding-agent/) (updated 2026-10-23): commit a baseline, read the diff before approving, and know that uncommitted files aren't protected. **P/H**
- *Options for minimising security risks (sandboxing, VMs)* (all **H**, as a cross-vendor comparison ⚠)
  - Claude Code, [Sandboxing](https://code.claude.com/docs/en/sandboxing):
    - off by default;
    - by default it can still read `~/.ssh`;
    - some tools run outside the sandbox.
  - Claude Code, [Dev containers](https://code.claude.com/docs/en/devcontainer): a container doesn't stop credentials inside it from being stolen.
  - OpenAI Codex, [Sandboxing](https://learn.chatgpt.com/docs/sandboxing): read-only, workspace-write and full-access modes.
  - [containers.dev](https://containers.dev/). **P**
- *Data that cannot be accessed by AI*
  - Carroll, S. R. et al. 2020. [The CARE Principles for Indigenous Data Governance](https://doi.org/10.5334/dsj-2020-043). *Data Science Journal* 19: 43. CC BY. **H/A**; also the [GIDA one-pager](https://www.gida-global.org/careprinciples). **P**
  - Chapman, A. D. 2020. [Current best practices for generalizing sensitive species occurrence data](https://doi.org/10.15468/doc-5jp4-5g10). GBIF. CC BY-SA. **H**
  - NIH. 2023. [NOT-OD-23-149: Using generative AI technologies in the NIH peer review process](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-23-149.html). It prohibits AI in peer review because there is "no guarantee of where data are being sent". **P** (quote)
  - NSF. 2023, updated 2026. [Use of generative AI in the merit review process](https://www.nsf.gov/policies/ai/merit-review). Material uploaded to non-approved AI tools is "considered to be entering the public domain". **P** (quote)

---

## Proposed activity: choosing a model and setting (decision grid)

_Draft added 2026-11-13. The ratings and prices are illustrative; check and date them when the content is written ⚠._

**Learning objective.** *Compare* the tradeoffs between settings for using AI, and *choose* one that fits a research task and its data.

The activity has two parts:
- a reference grid comparing settings;
- a short worksheet that learners fill in for a specific task.

### Part 1: Reference grid (where and how you run the model)

| Setting | Data sensitivity: what you can safely share | Cost to you | Capability | Reproducibility | Environmental footprint |
|---|---|---|---|---|---|
| **Free consumer chat** (free tiers of ChatGPT, Claude, Gemini) | Public or toy data only. Inputs may be used for training and kept for years. | Free, with usage limits | High, though free tiers may get smaller models | Low. The model changes without notice, and you often can't tell which version you used. | Hard to know. Large models in vendor data centres. |
| **Paid individual plan** (e.g. Claude Pro, ChatGPT Plus) | Public and non-sensitive data. Check the training opt-out setting. | About $20/month ⚠ | Highest | Low to medium. You can choose the model, but versions are retired. | Hard to know. Often the largest models. |
| **Institutional tool** (e.g. ASU CreateAI) | Whatever your institution has approved it for, often internal or FERPA data | Free to you | High (often the same vendor models) | Medium. Depends on what your institution offers and records. | Similar to vendor cloud |
| **National research resource** (e.g. Jetstream2) | Non-sensitive research data. Not used for training. | Free with an ACCESS account (US) ⚠ | Medium to high (open-weight models) | Medium to high. Named open-weight models, but the hosted list changes. | Shared research data centre; smaller models available |
| **Local model** (e.g. Ollama on your laptop) | Most sensitive data, since nothing leaves your machine. Check your data agreements. | Free, but needs 16 GB+ memory | Lower, limited by your hardware | Highest. You can keep the exact model file. | Lowest per task, and measurable on your own machine |

The point to draw out is that **no row wins on every column**. The best capability usually comes with the least control over data and reproducibility.

### Part 2: Worksheet for a task

Learners pick a task: their own, or one of the scenarios. They rate how much each criterion matters (low / medium / high), say why, and then choose a setting.

**Example scenario.** You want AI help writing R code to clean five years of point-count data for a threatened bird species. The data include exact nest locations shared under a state agency permit.

| Criterion | How much does it matter for this task? | Why |
|---|---|---|
| Data sensitivity | **High** | Exact locations of a threatened species; the permit restricts sharing. |
| Cost | Medium | No grant budget for AI. |
| Capability | Medium | Routine data cleaning, not new methods. |
| Reproducibility | High | The cleaning steps must be documented for the agency report. |
| Environmental footprint | Low to medium | One-off task. |

**A reasonable choice:**
- Use an institutional tool or a local model if the real data are needed.
- *Better still:* share only the column names and a few **made-up rows** with any tool. Ask for code (not results), run the code yourself on the real data, and record the model and date.

**Debrief questions:**
- Did "share structure, not data" change which settings became acceptable? (It usually opens up all of them.)
- Which criterion decided it?
- What would change if the data were public (e.g. from a public LTER repository)?

### Notes for the team
- **Use two or three contrasting scenarios:**
  - a public dataset with a hard modelling question (capability matters most);
  - the sensitive-species case above (data sensitivity matters most);
  - a repeated batch task (cost and footprint matter most).
- **Links to other modules:**
  - The footprint column connects to section 3's EcoLogits activity and to Module 5.
  - "Share structure, not data" and recording the model and date are what Module 3 practises hands-on.
  - This could be the comparison activity shared by Modules 1 and 3.
- **Keep the ⚠ items** (prices, eligibility, what each tool is approved for) in the dated snapshot, and link to trackers.
- **Ask learners to check their own institution's data classification** (e.g. ASU's Data Classification Tool) rather than relying on the grid.

---

## Keeping this section current
- Put the **stable ideas** in the main text:
  - the three dimensions (where it runs, how open, how autonomous);
  - the openness spectrum;
  - free ≠ private;
  - reproducibility;
  - the lethal trifecta.
- Put **model names, numbers, prices and data-use terms** in one dated callout ("As of …", using Quarto's `date-modified`). Mark them ⚠, and link to trackers (Epoch AI, Artificial Analysis, Arena, the Open Source AI Index) rather than copying their figures.
- Ask one named person to re-check the callout each semester against a short list:
  - Mollick's latest guide;
  - the Stanford AI Index;
  - the Transparency Index;
  - Epoch's open–closed gap;
  - vendor data-use pages.

## Not verified (2026-11-11)
- OpenAI data-controls pages (blocked automated access).
- The University of Michigan and Harvard AI tool pages (blocked).
- The text of OpenAI's *A practical guide to building agents* (PDF not readable).
- The UNESCO guide PDF (404) and the licence of the Tiulkanov flowchart.
- The full text of Spirling 2023 (paywalled).
- Licences for the AI Index, FMTI, Willison, Mollick, Brown's book and Hopper. Treat these as link-only.
