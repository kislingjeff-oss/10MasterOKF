---
okf_version: "0.2"
---

# 1.0 Master OKF

The single starting point for all of Jeff Kisling's Open Knowledge Format bundles on My Drive. It does two things:

1. **Catalogs every bundle.** One record per bundle says where it lives, what it is the canonical home for, and whether it is current or a superseded copy.
2. **Holds copies of the smaller, one-of-a-kind bundles**, so the GPAS, Bear Creek, Throughlines, Resilience Hub, march, Nodes and Channels, and Autonomous warfare material can be read, searched and loaded into NotebookLM or a Claude project from one folder.

Large archives (All Blog Posts, OKF-channels-knowledge, Original Works, the Obsidian vaults) are **linked, not copied**. Each is already the de-duplicated home of its material, and copying it would add another full copy to the Drive.

Everything here is a copy or a new record. **No original was moved, changed or deleted.**

## Start here

* [Catalog of all 23 bundles](catalog/index.md) - status, location and canonical role of each
* [Duplicates and canonical copies](guide/duplicates-and-canonical-copies.md) - which copy to use when the same writing appears in several places
* [Exclusions and permissions](guide/exclusions-and-permissions.md) - privacy choices and the Nancy Osborn Johnsen permission restriction
* [Throughlines guardrails](bundles/throughlines/guardrails/index.md) - read before quoting or writing about Jeff's life

## Copied bundles (425 concept files)

| Bundle | Concepts | What it holds |
|---|---|---|
| [GPAS](bundles/gpas/index.md) | 50 | Great Plains Action Society: organization, initiatives, campaigns, the Urban Resilience Hub, partners, people, solidarity |
| [Bear Creek Historic Documents](bundles/bear-creek-historic-documents/index.md) | 54 | Concept notes for the Bear Creek archive: minutes, deeds, meetinghouse, narratives, people |
| [Bear Creek governance and the safe](bundles/bear-creek-governance/index.md) | 7 | Clerk succession, business roles, interest survey; transcriptions from the meetinghouse safe |
| [Mutual Aid: Bear Creek and Iowa](bundles/mutual-aid/index.md) | 10 | From Committee to Mutual Aid, Rooted and Reaching, roles, phone tree, Epistle to Friends |
| [Throughlines](bundles/throughlines/index.md) | 52 | Five throughlines; people, places, events, organizations; guardrails |
| [Resilience Hubs](bundles/resilience-hubs/index.md) | 39 | Visitor protocols, teachings, the Walking in a Good Way curriculum, handouts |
| [First Nation-Farmer Climate Unity March](bundles/first-nation-farmer/index.md) | 198 | The 2018 march: dispatches, reflections, documents, history, teachings, apps, media |
| [Nodes and Channels](bundles/nodes-and-channels/index.md) | 11 | The federated framework: Channels, RIM, NewCO, Solidarity Corps, mutual aid |
| [Autonomous warfare](bundles/autonomous-warfare/index.md) | 4 | Reference list of Jeff's writings on AI and war; project notes |

## Linked bundles (not copied)

* [All Blog Posts](catalog/all-blog-posts.md) - 3,237 posts from eight blogs, 2015 to 2026. **The home of every published post**
* [OKF-channels-knowledge](catalog/channels-knowledge.md) - the working Channels Into Knowledge corpus
* [Original Works (OKF 0.2)](catalog/original-works.md) - **only Jeff's own words**
* [United Panther Party](catalog/united-panther-party.md) - UPP posts and the Rising curriculum (mostly others' writing)
* [1.0 Global unrest](catalog/global-unrest.md) - posts on eight topics, pulled for analysis
* [OKF-google-keep](catalog/google-keep.md) - 707 Keep notes (the private `Misc/` folder is not carried here)
* [Master Markdown Vault](catalog/master-markdown-vault.md), [My Writings Vault](catalog/my-writings-vault.md), [Obsidian Vault](catalog/obsidian-vault.md) - the three Obsidian vaults

Superseded copies and the excluded correspondence bundle are listed in the [catalog](catalog/index.md).

## Directories

* [catalog/](catalog/index.md) - one `type: Bundle` record per bundle
* [bundles/](bundles/index.md) - the copied bundles, each with its own index and log
* [guide/](guide/index.md) - duplicates, exclusions and permissions
* [references/](references/index.md) - `validators/` (okf-validate.py, okf-reindex.py)

## Maintenance

Check conformance with `python3 references/validators/okf-validate.py .` from this folder. The copies in `bundles/` are a snapshot from 2026-11-09. When a source bundle changes, re-copy it from the source rather than editing the copy. [log.md](log.md) records what was done.

## Bundle history

* [Update log](log.md) - changes to this bundle, newest first
