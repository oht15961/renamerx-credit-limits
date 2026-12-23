# RenamerX Free: What the 50-Credit Plan Actually Includes, Where It Runs Out, and Whether the $36 Pro License Is Worth It

RenamerX is a desktop app for macOS and Windows that renames files by reading what's inside them — documents, images, videos, even camera RAW files. Instead of leaving you with `scan001.pdf` and `IMG_4821.jpg`, it suggests descriptive filenames based on file content and metadata, and you approve every change before anything on disk is touched.

Most pages ranking for "RenamerX free" will tell you the free plan comes with 50 credits a month and stop there. The details underneath that number matter a lot more than the number itself: what a credit actually pays for, what happens when you run out mid-batch, and which everyday actions never cost you anything. This article covers all of it, plus the honest math on when the $36 lifetime Pro license makes sense.

One note up front: the purchase links marked 👉 in this article are affiliate links. I earn a commission if you buy through them — it doesn't change your price.

## The two plans, side by side

| Plan | Price | What's included | Where to get it |
| --- | --- | --- | --- |
| **Free** | $0, forever | 50 credits/month, batch rename, file organization, naming templates, local AI processing, review & undo. No Watch Folders, no Auto Apply. | No purchase needed — just install |
| **Pro** | $36 one-time, lifetime license | Unlimited credits, plus Watch Folders and Auto Apply on top of everything in Free | [Buy the $36 lifetime Pro license through RenamerX's official checkout](https://www.creem.io/affiliate?code=AFFPITIGS8RX) |

There is no subscription here. Pro is a single payment and the license stays valid for life — no renewal bill ever arrives. RenamerX notes that regional pricing and availability can vary slightly, but the headline number is US$36 one-time. Your license key shows up right after checkout and also lands in your email receipt.

## What you actually get for free

The free plan isn't a crippled demo. It includes the core loop that makes RenamerX different from ordinary batch renamers:

- **Batch import** of individual files or whole folders — documents, images, videos, and camera RAW formats
- **Local AI processing** on your own device, with reusable naming templates so results stay consistent (you define fields like dates, clients, or project names)
- **Review before anything changes** — you can edit or skip every suggestion
- **Apply in bulk, and undo** supported changes afterward

The 50 monthly credits only pay for one step in that loop: generating a new AI-suggested name. Everything else — importing, editing suggestions, applying, undoing — is unlimited and free.

That's the distinction most quick summaries miss. If you generate names for 30 files and then spend an afternoon tweaking the template and re-editing individual suggestions, you still have 20 credits left. A credit is spent when RenamerX successfully creates a new name for one file, nothing else.

## How the credit mechanics actually work

RenamerX reserves 1 credit the moment it starts generating a name for a file, but the reservation only converts into a real charge if the name is created successfully. Concretely:

| Action | Costs a credit? |
| --- | --- |
| Importing a supported file | No |
| Skipping an unsupported or temporary file | No |
| Generating a new name for one file | Yes — 1 credit |
| A failure before a name is created | No — the reserved credit is returned |
| A successful retry | Yes — the successful attempt is what counts |
| Editing or reviewing a name already in your workspace | No |
| Applying, undoing, or moving files | No |

So a failed batch because of a model hiccup or a processing error doesn't burn your allowance. And once a name exists, you can circle back to it, revise it, apply it, or undo the rename as many times as you like without touching credits.

Credits reset to 50 at the start of each calendar month. There's no rolling over and no partial credit — it's a fresh 50.

## What running out actually feels like

If you exhaust all 50 credits, RenamerX stops generating new names until the next month. Files that couldn't be processed show a **Failed** status with a credits-exhausted error. Importantly, this doesn't strand your existing work: any names RenamerX already created stay in your workspace. You can still review and edit items marked **Needs review**, apply them, and undo eligible applied renames. Only new AI generation is blocked.

You can check your plan and remaining credits any time under **Preferences → License & Billing**.

## When the free plan is genuinely enough

Honest answer: if you rename fewer than about 50 files in a typical month, the free plan covers you indefinitely. Cleaning out a scans folder, organizing a photo dump after a trip, tidying up a month of downloads — one batch of 50 is often exactly one month's mess. And since only name *generation* costs credits, one credit can back a lot of downstream editing and applying.

The free plan also includes local AI, so your file contents don't have to leave your machine even on the $0 tier.

## When $36 Pro earns its keep

Two situations push people to Pro:

**You process more than ~50 new files a month.** Photographers, people digitizing archives, anyone wrangling a constant stream of scanned paperwork. If you regularly hit the wall, the wait until next month gets old fast.

**You want the folder to take care of itself.** Watch Folders and Auto Apply are Pro-only. Free users can't monitor incoming files at all; Pro monitors a folder and processes files as they arrive, with Auto Apply handling new files without a per-batch review step. If your workflow is "files land in this folder, they should get named and sorted automatically," that's the entire reason Pro exists.

Given that comparable desktop utilities charge monthly or yearly subscriptions, a $36 one-time payment for unlimited credits tends to pay for itself quickly if you're a heavy user. And because it's lifetime, there's no renewal date to remember.

👉 [Get the Pro license — $36, one payment, unlimited credits, Watch Folders and Auto Apply included](https://www.creem.io/affiliate?code=AFFPITIGS8RX)

## Activating and living with the license

After checkout, open **Preferences → License & Billing**, select **Activate Key**, and paste your key. Confirm that **Pro** appears before you set up a Watch Folder.

Two mechanics worth knowing:

- **Offline use is fine for a week at a time.** RenamerX re-validates the license roughly every 24 hours after the last successful check. Each successful validation starts a fresh 7-day offline grace period, so temporary network problems won't kick you off Pro. If the service confirms a license is revoked or inactive, the device drops back to Free and Watch Folder monitoring stops.
- **Moving to a new machine takes two steps.** Deactivate on the old device (same Preferences page), then activate the key on the new one. Deactivation doesn't delete your files, templates, or rename history.

If activation fails, the usual culprits are the network, stray spaces around the key, or another device already holding the activation slot.

## Local AI requirements and privacy

The built-in local model runs on Apple silicon Macs and Windows x64 PCs with a compatible GPU. It needs a large one-time model download — roughly 3.4 GB per the developer's launch notes, with the Microsoft Store listing quoting 3.7–3.9 GB depending on how sizes are measured — and setup checks your hardware's compatibility before downloading. On Windows you'll need Windows 10 version 1809 or later, an x64 machine, and the WebView2 runtime; the lighter external-provider path downloads only about 230 MB.

Prefer not to run the local model? You can connect Ollama or LM Studio locally, or cloud providers including OpenAI, Google Gemini, DeepSeek, and Alibaba Cloud's Qwen, or any OpenAI-compatible endpoint. Note that cloud providers send file content and metadata to that provider, and their own privacy, retention, and billing terms apply. Any fees or quotas those services charge are separate from RenamerX's credits — including on Pro.

## Don't confuse this with the other RenamerX

There's a name collision worth flagging: a separate open-source project called reNamerX exists on GitHub, built with Tauri for Windows. It's a solid rule-based batch renamer — text operations, case changes, sequential numbering, live preview, undo — released under the MIT license. If all you need is "append a date to 300 filenames by rule," that free tool does the job and costs nothing.

What it doesn't do is read file contents. RenamerX, the app this article covers, exists for the other problem: files whose *names* tell you nothing and you need AI to look inside them. If your filenames are already meaningless garbage like `IMG_4821.jpg`, rule-based renaming just produces systematically meaningless garbage — and that's where the AI approach earns its price.

## How it stacks up if you're shopping around

QuickMove (Windows, ~$29.99 one-off) is a rules-based file mover — great at routing known file types to known folders, but it doesn't read document contents to invent names. Zush is the closest AI competitor on Mac and Windows, with 145+ naming blocks and folder monitoring, but it leans on cloud AI providers more heavily. RenamerX's differentiator is local-first processing plus a genuinely one-time price instead of a subscription.

One honest caveat: RenamerX is a young product — the company was founded in 2026, English is currently the only supported language, and support is online documentation and videos rather than a long track record. The lifetime license is only as durable as the product behind it. That's the trade you're accepting at $36; if that worries you, the free plan is a no-risk way to evaluate the workflow first.

## The short version

Install it free, spend your 50 credits on a real batch, and pay attention to whether the workflow clicks. If you never approach the limit and don't need folder automation, you're done — free forever. If you hit the wall two months in a row or keep wishing the folder could just handle itself, the $36 lifetime Pro license is the cheapest way to stop thinking about credits entirely: 👉 [RenamerX Pro — $36 once, unlimited credits, Watch Folders, Auto Apply](https://www.creem.io/affiliate?code=AFFPITIGS8RX)
