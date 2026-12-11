# AI x Science Hackathon Starter

A ready-to-fork template for participants of the [**Scripps Research
AI x Science Hackathon**](https://luma.com/76z72fvh)
(Dec 11–14, 2026, Kresge Library, La Jolla), the kickoff event for the
new AI x Science student club, successor to the Computational Biology &
Bioinformatics (CBB) affinity group.

| When | What |
|---|---|
| **Fri, Dec 11, 9:00am** | Kickoff: talks, AI showcase, AWS talks, and a preview of this starter kit (12:15pm). Hacking starts after lunch. |
| **Sat–Sun, Dec 12–13** | Hack with your team. |
| **Mon, Dec 14, 9:30am** | Team presentations, judging, and awards, followed by lunch. |

See the [event page](https://luma.com/76z72fvh) for the latest schedule.

> Adapted from the [May 2026 CBB Hackathon starter](https://github.com/scripps-cbb/scripps-hackathon-starter).

It gives you, out of the box:

- A **Claude Code** workspace pre-configured with two specialized skills:
  - `/hackathon-aws` — full context on the hackathon's AWS account
    (VPC, EC2, S3, EICE SSH, Bedrock)
  - `scripps-garibaldi-hpc` — Garibaldi cluster conventions, Slurm
    templates, GPU job patterns
- **Setup guides** for both platforms ([AWS_SETUP.md](AWS_SETUP.md) and
  [HPC_SETUP.md](HPC_SETUP.md))
- **Three "Hello World" exercises** ([hello-world/](hello-world/)) that
  get you fluent with Claude Code (slash commands + auto mode) and
  then validate your HPC and AWS accounts

---

## Never used GitHub before? Start here.

Welcome! This page is the homepage of a **repository** — a folder of
files tracked by Git. You don't need to learn Git to use this template.
The fastest path:

1. **Get the code on your laptop.** Pick whichever path fits you:
   - **Fork (recommended if you want to keep your work).** Sign in to
     GitHub, click **Fork** at the top right of the repo page, then
     clone *your fork* — e.g. `git clone https://github.com/<your-username>/hackathon-starter`.
     This gives you a personal copy you can commit to all weekend, share
     with teammates, and revisit after the hackathon. Drop your project
     code in a new folder of your fork (e.g. `my-project/`) so it lives
     alongside the starter setup.
   - **Clone read-only.** `git clone https://github.com/AIxScience-club/hackathon-starter`
     — quickest if you already have a git account but don't plan to
     push code back.
   - **Download ZIP (no GitHub account needed).** Click the green
     **`<> Code`** button → **Download ZIP** → unzip it somewhere you
     can find again. Lowest friction; you won't be able to push your
     code back to GitHub from this copy. (The unzipped folder is named
     `hackathon-starter-main`; use that name in step 3.)
2. **Install Claude Code in your terminal** if you haven't already
   (full guide: <https://code.claude.com/docs/en/terminal-guide>). On
   Mac/Linux, open **Terminal** and run:

   ```bash
   curl -fsSL https://claude.ai/install.sh | bash
   ```

   If `claude` then says *command not found*, add the install folder to
   your PATH and reload your shell:

   ```bash
   # Mac (default zsh shell)
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
   # Linux / bash
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc
   ```

   **On Windows:**

   1. Install [Git for Windows](https://git-scm.com/downloads/win)
      (accept the defaults). Claude Code uses its Git Bash to run the
      kit's bash commands, such as `./test_skill.sh`.
   2. Open **PowerShell** (no admin needed) and run the command below.
      It shows no progress while it downloads, so give it a minute.

      ```powershell
      irm https://claude.ai/install.ps1 | iex
      ```

   3. Open a **new** PowerShell window and continue with step 3 below.

   If `claude` then says *is not recognized*, add the install folder to
   your PATH, then open a new PowerShell window:

   ```powershell
   [Environment]::SetEnvironmentVariable('PATH', [Environment]::GetEnvironmentVariable('PATH','User') + ";$env:USERPROFILE\.local\bin", 'User')
   ```

   Prefer not to use a terminal? The
   [Claude Code desktop app](https://code.claude.com/docs/en/desktop-quickstart)
   works too.
3. **Open this folder in Claude Code and log in.** On Mac/Linux:

   ```bash
   cd hackathon-starter     # or hackathon-starter-main if you downloaded the ZIP
   claude
   ```

   The first time, Claude Code asks you to log in: choose your Claude
   account and sign in with your **Scripps** account. On Windows, in
   PowerShell (adjust the path to wherever you put the folder):

   ```powershell
   cd $HOME\Downloads\hackathon-starter-main
   claude
   ```
4. **Start the Hello World.** Claude Code is now waiting for you to type.
   Paste this as your first message:

   ```text
   Open hello-world/hello_claude.md and walk me through it step by step.
   ```

   Then continue with the rest of the [Quickstart](#quickstart) below (HPC,
   then AWS). The exercises take ~15 minutes total and tell you exactly
   which piece (if any) of your setup needs attention.

You'll spend almost all of your hackathon time *talking to Claude in
plain English* — telling it what you want, and letting it run the
commands. The skills in this repo are what make that work for AWS and
HPC specifically.

> **Stuck?** Open Claude Code in this folder and just ask. The skills
> teach Claude what's in this repo, so questions like "what does this
> file do?" or "I got this error — what should I try?" work well.

---

## What's in this repo

```
.
├── README.md                       <- you are here
├── AWS_SETUP.md                    <- set up AWS CLI + SSO + the skill
├── HPC_SETUP.md                    <- set up Garibaldi HPC access
├── test_skill.sh                   <- end-to-end AWS smoke test (bash)
├── hello-world/
│   ├── README.md                   <- three-exercise walkthrough
│   ├── hello_claude.md             <- "drive Claude Code" (slash cmds, modes)
│   ├── hello_hpc.slurm             <- "does Slurm work?" (Garibaldi)
│   └── hello_aws.py                <- bonus: "does AWS Bedrock work?" (Python)
└── .claude/
    ├── commands/
    │   └── hackathon-aws.md        <- the /hackathon-aws slash command
    └── skills/
        └── scripps-garibaldi-hpc/
            └── SKILL.md            <- auto-loaded HPC skill
```

---

## Quickstart

> **TL;DR — one-prompt smoke test (for experienced users).** Open Claude
> Code in any folder, paste the prompt below, and it'll clone this repo
> and run the Hello World end-to-end. **New to all this? Skip this box
> and follow the four numbered steps below instead — they explain what
> you're doing as you go.**
>
> ```text
> Clone https://github.com/AIxScience-club/hackathon-starter onto
> my Desktop, cd in, then run the Hello World as a smoke test:
>
> - Skip hello_claude.md (the Claude Code tour) — I already know the
>   basics.
> - Lint hello-world/hello_hpc.slurm with `bash -n` and report any
>   issues. Don't try to submit it.
> - Run `AWS_PROFILE=<MY_PROFILE> ./test_skill.sh`. If my
>   token is expired, tell me to run `aws sso login --profile
>   <MY_PROFILE>` and wait for me to confirm before retrying. The
>   script will create an S3 bucket, briefly launch a t3.micro, and
>   terminate it — that's expected.
> - If you can pip install boto3, also run hello-world/hello_aws.py
>   with my profile to confirm Bedrock works.
> - Stop and ask me before terminating or deleting anything I didn't
>   create in this session.
>
> End with a punch list of any failures and what I should do next.
> ```
>
> Replace `<MY_PROFILE>` with your AWS SSO profile name (both places).
> No profile yet? Walk through [AWS_SETUP.md](AWS_SETUP.md) first, then
> come back here.

### 1. Get fluent with Claude Code (5 minutes)

[hello-world/hello_claude.md](hello-world/hello_claude.md) is a short
guided tour. Keep it open in your browser and type each prompt it gives
you into Claude Code (started with `claude` in this folder). Or just ask
Claude to lead you, in plain English:

```text
Open hello-world/hello_claude.md and walk me through it step by step.
```

You'll try slash commands, switch into auto-accept-edits / plan mode,
and run **auto mode** so you've seen all of it once before it matters.

### 2. Set up the HPC (5 minutes once your account is provisioned)

Follow [HPC_SETUP.md](HPC_SETUP.md). At the end you'll `sbatch
hello_hpc.slurm` and see your job run on a Garibaldi compute node.

### 3. Set up AWS (10 minutes, one-time)

Follow [AWS_SETUP.md](AWS_SETUP.md). At the end you'll run:

```bash
AWS_PROFILE=<your-profile> ./test_skill.sh
```

It creates an S3 bucket, reads a public dataset, launches and terminates
a tiny EC2 instance, and tells you PASS/FAIL for each step.

### 4. Talk to Claude

Open this repo in Claude Code and try any of these:

```text
/hackathon-aws launch a t3.medium and SSH into it

write me an sbatch script for Garibaldi that runs train.py on 1 GPU for 4 hours

create an S3 bucket called scrippsresearch-hackathon-<myname> and upload my results folder

I got "Token has expired" — what now?
```

The first request hits the AWS slash command. The second auto-loads
the HPC skill. The third works with either, depending on context. The
fourth is just a normal conversation — Claude already knows what to do
because the skills tell it.

---

## Bring your own data

There's no shared project dataset this time. Teams work on their own
data, uploaded to S3 in the hackathon AWS account. Once your SSO is set
up ([AWS_SETUP.md](AWS_SETUP.md)) and `aws sso login` has succeeded:

```bash
# Make a bucket for yourself or your team (once). Names are global,
# so include your name or team name.
aws s3 mb s3://scrippsresearch-hackathon-<yourname>   --region us-west-2 --profile <your-profile>

# Upload a data folder from your laptop
aws s3 sync ./my-data/ s3://scrippsresearch-hackathon-<yourname>/my-data/   --profile <your-profile>

# Pull it down later (laptop, EC2, or HPC scratch)
aws s3 sync s3://scrippsresearch-hackathon-<yourname>/my-data/ data/   --profile <your-profile>
```

Or just ask Claude: *"/hackathon-aws make me a bucket and upload my
`results/` folder."* The `/hackathon-aws` command also explains how to
share a bucket with teammates.

> **Before you upload:** only bring data you're allowed to put in a
> shared cloud account. No patient identifiers or other restricted data.
> Check with your PI if you're unsure.

> **Big datasets?** Copy only what you need. `aws s3 cp --recursive`
> and `aws s3 sync` both accept `--exclude '*'` / `--include 'pattern'`
> so you can grab e.g. just the `.pdb` files. For 10+ GB transfers,
> consider running the `sync` from an EC2 instance instead of your
> laptop. S3 to EC2 traffic in `us-west-2` is free via the VPC
> gateway endpoint.

---

## How the Claude tooling works (in 60 seconds)

There are two kinds of context-providers in this repo:

- **Slash commands** live in `.claude/commands/`. You invoke them
  explicitly: `/hackathon-aws <your request>`. Use this when you want
  to be sure Claude has the full AWS context loaded.
- **Skills** live in `.claude/skills/<name>/SKILL.md`. Claude loads
  them automatically when your question matches the skill's
  description. You don't type anything special — just ask about
  Garibaldi and the cluster skill kicks in.

Both files are plain Markdown — open them and read along if you're
curious. Editing them changes how Claude behaves in your session.

---

## Personalize before you start

A few values in this template point at the maintainer's defaults.
Update them once and the rest of the toolchain follows:

| File | What to change |
|---|---|
| [test_skill.sh](test_skill.sh) | Run it as `AWS_PROFILE=<your-profile> ./test_skill.sh`, or set `PROFILE` at the top once. The test bucket name is built from your profile name. |
| [hello-world/hello_aws.py](hello-world/hello_aws.py) | Pass `--profile <your-profile>`, or set `AWS_PROFILE`. |
| [.claude/commands/hackathon-aws.md](.claude/commands/hackathon-aws.md) | Nothing to edit. When you start a Claude session, just tell it "use profile `<yours>` for all AWS commands" and it will. |

If you'd like Claude to remember your profile across sessions, ask it
to save a memory: *"Remember that my AWS profile is `jdoe-scripps`."*

---

## Where to go from here

- Hackathon page and schedule: <https://luma.com/76z72fvh>
- AWS account ID / SSO portal: see [AWS_SETUP.md](AWS_SETUP.md)
- HPC contact: `hpc@scripps.edu` (for Garibaldi account requests)
- Claude Code docs: <https://docs.claude.com/en/docs/claude-code>

Good luck and have fun. The whole point of the weekend is to try
something you wouldn't normally try — the tools in this repo are here
so the **infrastructure** isn't what slows you down.
