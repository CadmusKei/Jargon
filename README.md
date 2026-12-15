<div align="center">

# Team Jargon

**University of the Western Cape at the CHPC 2026 Student Cluster Competition**

![Competition](https://img.shields.io/badge/CHPC-SCC26-1f6feb?style=for-the-badge)
![University](https://img.shields.io/badge/UWC-Team%20Jargon-8957e5?style=for-the-badge)
![Automation](https://img.shields.io/badge/Ansible-automated-ee0000?style=for-the-badge&logo=ansible&logoColor=white)
![Nix](https://img.shields.io/badge/Nix-flakes-5277c3?style=for-the-badge&logo=nixos&logoColor=white)

*Our notes, scripts, guides, and benchmark evidence from preparing for the Student Cluster Competition.*

[About](#about) · [What's inside](#whats-inside) · [Where to start](#where-to-start) · [Scripts](#scripts) · [Collab Agent](#collab-agent) · [The team](#the-team)

</div>

---

## About

Team Jargon is the University of the Western Cape's entry into the [CHPC Student Cluster Competition](https://www.chpc.ac.za/) 2026. This repository is our shared workspace for getting ready: it holds everything we built, tried, broke, and fixed along the way.

It was used to:

- **Track progress** through the internal selection round, one folder per member and per tutorial.
- **Store evidence** such as benchmark screenshots, decision logs, failure logs, and results.
- **Automate cluster work** with Ansible playbooks that provision nodes and build and run HPL (High Performance Linpack).
- **Write guides** for the current distro and software versions, so the next person does not repeat our mistakes.
- **Document the Collab Agent project**, the 10-week CSIR/CHPC project that ran alongside the cluster work.

If you are a future team, a judge, or just curious about how a student cluster team prepares, this repo is meant to be readable from the top down.

---

## What's inside

```text
Jargon/
├── Guides/                          Step-by-step team guides for current distro and software versions
├── Tutorial_Briefs/                 Official tutorial briefs (2025 and 2026)
├── Internal Selection Prep/         Individual prep done before the internal selection round
├── Internal Selection Tutorials/    Submitted work for each tutorial and challenge
├── Scripts/                         Ansible playbooks, Makefile, and cluster automation
├── Selection Prep/                  June 2026 prep notes and cheatsheets
├── Collab Agent/                    CSIR/CHPC human-agent collaboration project
├── NixOS/                           NixOS configuration and notes
└── README.md
```

| Folder | What it is |
|--------|------------|
| [`Guides`](./Guides) | Step-by-step guides written by the team for the distro and software versions we actually used |
| [`Tutorial_Briefs`](./Tutorial_Briefs) | The official briefs for each tutorial, split into `2025` and `2026` |
| [`Internal Selection Prep`](./Internal%20Selection%20Prep) | Individual prep work: Btop from source, Fastfetch, HPL install, and passwordless SSH |
| [`Internal Selection Tutorials`](./Internal%20Selection%20Tutorials) | Work submitted for Tutorials 1 to 3 and Challenge 1, with screenshots and documentation |
| [`Scripts`](./Scripts) | Ansible playbooks and automation for provisioning and benchmarking the cluster |
| [`Selection Prep`](./Selection%20Prep) | June 2026 prep notes, plus Ansible and Regex cheatsheets |
| [`Collab Agent`](./Collab%20Agent) | Documents and tooling for the CSIR/CHPC Collab Agent project |
| [`NixOS`](./NixOS) | NixOS configuration and related notes |

<details>
<summary><b>Detailed folder layout</b></summary>

```text
Internal Selection Prep/
├── Prep_Btop_From_Source/           Btop built from source, one subfolder per member
├── Prep_Fastfetch/                  Fastfetch configuration and output screenshots
├── Prep_HPL_Install/                HPL benchmark installation screenshots
└── Prep_Passwordless_SSH/           Passwordless SSH setup screenshots

Internal Selection Tutorials/
├── _Challenge_1/                    Cluster setup and HPL
│   └── Documentation/               Decision log, failure log, results, reflection
├── _Tutorial_1/                     One subfolder per member
├── _Tutorial_2/                     One subfolder per member
└── _Tutorial_3/                     One subfolder per member

Selection Prep/
├── 2025 Challenge 1 Notes.md        Notes from Challenge 1
├── Ansible Cheatsheet.md            Ansible syntax reference
└── Regex Cheatsheet.md              Regex basics reference

Collab Agent/
├── CHPC SCC26 Project Overview.pdf
├── Understanding OpenStack Terms.pdf
├── Week 1 Overview OpenStack, Terraform, Ansible.pdf
└── flakes/
    └── DevOps/                      Nix flake for the DevOps tooling environment
```

</details>

---

## Where to start

Depending on why you are here:

| If you want to... | Go to |
|-------------------|-------|
| See how we set up and benchmarked a cluster | [`Internal Selection Tutorials/_Challenge_1`](./Internal%20Selection%20Tutorials/_Challenge_1) and its `Documentation/` folder |
| Reproduce our HPL setup | [`Scripts`](./Scripts) (see the [Scripts](#scripts) section below) |
| Follow a how-to written for our exact setup | [`Guides`](./Guides) |
| Learn the Ansible or Regex we leaned on | [`Selection Prep`](./Selection%20Prep) |
| Read what each tutorial asked for | [`Tutorial_Briefs`](./Tutorial_Briefs) |
| Look at the Collab Agent project | [`Collab Agent`](./Collab%20Agent) |

---

## Scripts

Everything in [`Scripts`](./Scripts) is meant to be run from the **headnode**.

| File | Purpose |
|------|---------|
| `Makefile` | Shortcuts for the common tasks, for example `make hpl` and `make run` |
| `inventory.ini` | Ansible inventory describing the headnode and compute nodes |
| `Bootstrap.sh` | Initial bootstrap for a fresh node |
| `create-user.yml` | Creates the user accounts on the cluster |
| `add-hostname.yml` | Sets up hostname entries across the nodes |
| `chrony-head.yml` | Configures time synchronisation on the headnode |
| `chrony-compute.yml` | Configures time synchronisation on the compute nodes |
| `hn.nft` | nftables firewall rules |
| `setup-hpl.yml` | Installs dependencies, then downloads and compiles HPL 2.3 with ATLAS on the headnode |
| `run-hpl.yml` | Prompts for an output folder and number, runs `xhpl`, and saves the result to `/home/kei/outputs/` |

Typical flow:

```bash
cd Scripts
make hpl    # provision and build HPL
make run    # run the benchmark and save the output
```

---

## Collab Agent

Alongside the cluster work, the team took part in a 10-week CSIR/CHPC project: building a gateway that lets humans and agents collaborate through chat platforms. The [`Collab Agent`](./Collab%20Agent) folder holds the project overview, the weekly learning material on OpenStack, Terraform, and Ansible, and a Nix flake (`flakes/DevOps`) that gives everyone the same DevOps tooling environment.

---

## The team

| Member | Institution |
|--------|-------------|
| Maxwell Kei Farouk | University of the Western Cape |
| Pride McPetane Mnisi | University of the Western Cape |
| Erin Jordan Salo | University of the Western Cape |
| Ashley Kieran Tom | University of the Western Cape |

---

## A note on the notes

The June 2026 notes in `Selection Prep` were written with the assistance of AI during prep sessions. Everything else, including the scripts, screenshots, logs, and guides, is the team's own work.
