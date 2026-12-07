# Tribe

Tribe is about giving people meaningful access to the information and experiences they accumulate over a lifetime (thoughts, recordings, relationships, knowledge, ideas, and creative work) and intelligent tools that help them understand it, connect it, and build on it. The goal is to help people preserve, understand, organize, connect, use, and create from that material, while keeping ownership of both the material and the understanding drawn from it. Tribe is a personal and collaborative storage platform, and this document covers all its parts: one place to keep, understand, share, and create with all of your files, on your own terms. It brings your photos, videos, documents, and notes together from old phones, drives, and online accounts into one library you own, stored at the level you choose, from only your computer up to cloud storage. Tribe reads what is inside your files, so you can ask questions in plain words and get answers that point to the real file. Tribes, private groups for the people you choose (family, friends, teams), let you share at full quality, message, pool storage, and work together on the same material. Above all, it is a place to make new things from your own material, such as videos, documents, and histories, with AI working alongside you or doing the whole job. Your original files are never changed. In a broader sense, Tribe explores how technology and AI can extend human potential.

**The source is private while Tribe is in active development. Code access is available on request.** This document is the full documentation. For a short introduction, see the [front page](README.md).

## Contents

- [In short](#in-short)
- [The goal: Workspace (planned)](#the-goal-workspace-planned)
- [The problems Tribe aims to solve](#the-problems-tribe-aims-to-solve)
- [How it enriches people's lives](#how-it-enriches-peoples-lives)
- [The one idea, and its rules](#the-one-idea-and-its-rules)
- [What Tribe brings together](#what-tribe-brings-together)
- [Storage, in depth (planned)](#storage-in-depth-planned)
- [Where it's going (planned)](#where-its-going-planned)
  - [A library that understands your life](#a-library-that-understands-your-life)
  - [Bringing everything in](#bringing-everything-in)
  - [Time, people, and places](#time-people-and-places)
  - [Tribes: private groups for the people you share a life with](#tribes-private-groups-for-the-people-you-share-a-life-with)
  - [Messaging, calls, and sharing](#messaging-calls-and-sharing)
  - [Every screen: TV, phone, computer](#every-screen-tv-phone-computer)
  - [More ways to create](#more-ways-to-create)
  - [Your AI context, owned by you](#your-ai-context-owned-by-you)
  - [Open and extensible](#open-and-extensible)
  - [Runs anywhere, even offline](#runs-anywhere-even-offline)
  - [For a lifetime, and beyond it](#for-a-lifetime-and-beyond-it)
- [How it's built](#how-its-built)
- [History](#history)
- [What works today](#what-works-today)
- [What's next](#whats-next)
- [Status](#status)

## In short

- **What it is:** a personal and collaborative storage platform for all your files, local-first. "Local-first" means it runs on your own computer and works offline. Your files stay yours, and you choose what to share and with whom.
- **Who is building it:** WatovB ([@WatovB](https://github.com/WatovB)) directs the product. He does not write code. A squad of AI agents, all running on Grok, does the building, testing, security review, design, and research. See [How it's built](#how-its-built).
- **What works today:** a local account, adding a folder, a browsable Library and Timeline with previews, controls for what Tribe reads, search, and answers that quote your files. See [What works today](#what-works-today).
- **What's next:** pointing Tribe at a whole drive, then photo descriptions, notes, suggested events, an assistant connector, and Workspace. See [What's next](#whats-next).
- **The goal:** [Workspace](#the-goal-workspace-planned), where you make anything from your own files, with AI helping step by step or doing the whole job.
- **Why it matters:** your life's material is scattered, locked in other companies' products, and hard to use. See [the problems](#the-problems-tribe-aims-to-solve) and [how it enriches people's lives](#how-it-enriches-peoples-lives).
- **Working or planned?** Only [What works today](#what-works-today) is built. Everything else in this document is the plan, and its headings say "planned".

## The goal: Workspace (planned)

Status: not built yet. Everything else in Tribe exists to make Workspace possible. Workspace is the place where you create from your own life's material.

- **Use any of your files, and make any kind of file from them.** Pull together photos, videos, recordings, notes, and documents. Then produce documents, edits, slideshows, books, and AI-made video. The result goes back into your library with its sources attached.
- **Work with the AI, or hand it the whole job.** You can go step by step: the AI proposes, you steer, and you approve or change each part. Or you can give it the whole task ("make a short video of this year's best moments") and review the result. You choose how much to take part, project by project. You can always watch its work as it runs, and you can stop it.
- **It already knows your library.** Workspace builds on everything Tribe has read, organized, and connected. You don't start from a blank page, and you don't hunt for files. Ask for "everything about the lake house" and the material is already there.
- **It organizes your files too.** The same assistant can sort and group your files and propose events, collections, and links. It proposes and you approve. Your originals never change.
- **Any model, any tool.** Use models that run on your computer, your own accounts with outside AI providers, or add-ons ("plugins") for editing and generation. You can swap any of them without losing your work. Video making is meant to grow in stages, from simple "cut this together" results to titles, music, and full edits.
- **Projects point to your files, they don't copy them.** A project refers to your files, or to an exact passage or clip. Nothing is duplicated, and everything you make can be traced back to its sources.
- **Worlds** are what you can build with the finished work: a photography gallery, a family history, a museum, a memorial, or a made-up place, shared with your tribe.

The long-term aim: a person with a lifetime of scattered material can turn it into films, books, histories, and projects without needing to be an editor, a developer, or an archivist.

## The problems Tribe aims to solve

Tribe starts from one belief: technology should serve a person's actual life, not the other way around. These are the problems it is built to address. For what people use today in each area, see [What Tribe brings together](#what-tribe-brings-together).

**Your stuff is scattered**

- Photos and videos are spread across old phones, laptops, USB sticks, drives in a closet, and several cloud accounts. Nobody has a complete picture of what they own.
- Decades of material sit in unlabeled folders. Old film, tapes, and prints are slowly being lost.
- The same photo exists in five places. Nothing says which copy is the real one, or whether any of them is backed up.
- Photos are lost when a phone breaks, a drive fails, an account is closed, or a platform shuts down.

**It's hard to find and use what you have**

- Search only matches file names. Finding "the video where we..." means scrolling for an hour.
- Notes, bookmarks, saved videos, and ideas are stuck in separate apps. Many people have years of unorganized notes that are hard to get out.
- Sorting a lifetime of files by hand is so much work that most people never start.
- Old files are forgotten. Nothing brings them back at the right moment.

**Sharing is clumsy and lossy**

- Text messages compress photos and videos. Email has size limits. Share links expire, and recipients are asked to make an account.
- Files shared in group chats sink in the scroll and are hard to find a month later.
- Everyone at an event has a piece of the pictures, and someone ends up chasing everyone for them afterward.
- Family videos are hard to watch together on the TV without a media server, setup, or a tangle of cables.

**You don't control your own data**

- Each company keeps your life in its own system, on its own terms. Leaving is hard, and subscriptions and lock-in make staying the easy choice.
- There is little privacy. Services scan and profile what you upload, and feeds are built around grabbing attention.
- Cloud storage is all-or-nothing. You can't say "this folder stays on my computer, and that one goes to my family."
- It's rarely clear where your files physically are, how many copies exist, or what happens if one fails.

**AI doesn't know you, and you don't own what it learns**

- Every assistant starts from zero, so you explain yourself again each time you switch.
- Assistants can't see your files, your history, or your projects. They only know what you paste in.
- What each company learns about you stays inside that company's product. You can't carry it with you.
- AI that does touch your material is often a black box. It rewrites things without showing sources, and it blurs what you said with what it guessed.

**Making things from your own material is out of reach**

- Turning a lifetime of footage and writing into a film, a book, or a family history takes a skilled editor and many hours of searching.
- Creative tools start from a blank project. They don't know your library, and what you make ends up scattered and cut off from its sources.

**People's stories disappear**

- Family history lives in older relatives' memories and in shoeboxes. When people pass away, the stories, voices, and context behind the photos go with them.
- Family trees are separate from the real photos, videos, and recordings. Relatives each build their own and never combine them.
- Everyday conversations with the people we love are rarely recorded or kept.
- Accounts and archives are locked or lost when someone dies, because nobody planned for it.

**Social media drifted from its purpose**

- Public feeds, follower counts, and algorithms replaced what social media was meant to do: keep the people who matter in touch.
- Sharing a memory became performing a life.

## How it enriches people's lives

These are the outcomes the plan aims at. They are goals, not features that exist today.

- **Families stay connected.** A private place for the people you share a life with: a shared timeline, chat and calls, shared events, and every family member's pictures in one record. There is no public feed and no follower count.
- **Memories are rediscovered.** Old photos and videos come back on their own ("one year ago"). You can ask for a memory in plain words and get it in seconds.
- **Children and grandparents meet through the family's own record.** A child can explore who their parents and grandparents were before they were born, see what the world was like when they were growing up, and ask "what was Dad like at my age?"
- **Stories and voices are preserved.** Older relatives can record their memories while they can. Relatives add their own recollections next to the photos they belong to.
- **A legacy that outlasts any device or company.** You can pass your library on under your own plan. What you chose never to share stays private. Living memorials can hold the voices of the people who made them.
- **A way to revisit what matters.** Familiar places and moments can be revisited. This may help with reminiscence and comfort. Tribe makes no medical claims.
- **Creating with your own life's material.** Documentaries, family histories, photo books, galleries, and games can be made from your own footage and writing, alone or with AI working alongside you (see [Workspace](#the-goal-workspace-planned)).
- **Less time hunting for files.** Tribe finds, organizes, and connects things for you. It asks small questions instead of making you sort.
- **You own your data.** You choose where each file lives, you can see every copy, and you can take everything out as ordinary files whenever you want.
- **AI that knows you, on your terms.** Assistants you authorize can use your own context, under your permissions, with a record of what they did. Your understanding stays yours when you switch assistants.
- **Together on every screen.** Family videos play on the TV, the phone does everything the computer does, and everyone shares the same library.
- **Peace of mind.** Your originals are never changed, your copies are checked, and deleting needs a deliberate button press. Your private files stay private.
- **Technology that gives time back.** You spend less time managing files and apps, and more time with the people and moments in them.

## The one idea, and its rules

Tribe's idea is one private library you own, with a layer of understanding on top that you control. Everything else is a view onto that same library: browsing, search, timelines, sharing with the people you choose, playing it on a TV, and making new things from it. Nothing is a separate app with its own copy of your life.

Rules that never change:

- **Originals are never touched.** Everything Tribe adds (descriptions, notes, links, edits) sits in a separate layer that you can review and undo.
- **Your word beats the machine's.** What you wrote and corrected is kept apart from what AI guessed. AI results are marked as suggestions, show their source, and never overwrite your corrections.
- **AI proposes, you decide.** Anything broad or destructive waits for your approval. Deleting always takes a deliberate button press.
- **Local first.** Storage, transcription (turning speech into text), vision (describing images), search, and creation can each run on your computer or somewhere else, chosen per job. Nothing goes online unless you turn it on, and nothing falls back to the cloud silently.
- **No lock-in.** Anything you put in can come back out as ordinary folders and plain-text files.
- **Private by default.** No ads. No public profiles or feeds. Groups are invite-only.

## What Tribe brings together

Today each of these is a separate product with its own copy of your stuff. Tribe plans to make them parts of one system that shares one library and one understanding of it. The aim is not to out-feature each of them. It is to make them work together. All rows describe the plan.

| Area | What people use today | The problem | What Tribe plans |
|---|---|---|---|
| Cloud storage and backup | Google Drive, iCloud, Dropbox, OneDrive, a home network drive | All-or-nothing. You upload to one company, can't see what is backed up where, and find it hard to leave. | Choose where each file lives, see every copy, and back up to places you pick. |
| Photo libraries and auto-upload | Google Photos, Apple Photos, Lightroom, phone auto-backup | Tied to one ecosystem. Uploads go only to that company's cloud. Duplicates everywhere. | Auto-upload to the folder, drive, or cloud you choose, in one library that spans every source and groups duplicates. |
| Media servers and streaming | Plex, Jellyfin, YouTube-style apps | Server setup, awkward remote access, and they only play files. They don't understand them. | Stream from your own drives to TV and phone, with a family memories feed. |
| Messaging and group chats | iMessage, WhatsApp, Messenger | Media gets compressed, files sink in the scroll, and the chat is separate from your library. | Messages that work from your library, with files kept at full quality and searchable. |
| File transfer | Email attachments, text messages, expiring links | Size caps, lost quality, expiring links, and recipients who need an account. | Send any file at any size and full quality, directly or by a link that works without Tribe. |
| Video and voice calls | FaceTime, Zoom, Meet | Calls vanish. Nothing keeps a record of a talk with someone who may not be here forever. | Calls inside a tribe, with optional recording that everyone agrees to, saved and transcribed. |
| Social media and family sharing | Facebook, Instagram, shared albums | Attention feeds, public by default, and a company owns your history. | Private invite-only groups and chronological timelines. No public feeds or follower counts. |
| Family history and genealogy | Ancestry, MyHeritage, FamilySearch, hand-built trees | Trees are cut off from the real photos, videos, and voices. Relatives build duplicate trees. | A family tree tied to the family's own files, with a merge step when two relatives build the same one. |
| Notes and personal knowledge | Apple Notes, Notion, Obsidian, Evernote | A silo that is hard to get data out of and disconnected from your media. | Notes are files with version history, linked to the people, events, and projects they belong to. |
| AI assistants and memory | ChatGPT, Gemini, Claude, Grok | Each keeps its own memory of you, none know your files, and you start over when you switch. | Context you own that any assistant you authorize can use, with permissions and a record of what it did. |
| Search | Desktop search, cloud search | Matches file names, not what is inside a video or photo. | Plain-language search and questions over what Tribe has read, with sources. |
| Creative and editing tools | Canva, Adobe, video editors, AI generators | You start from a blank project and import files by hand. Results end up scattered, with sources lost. | Workspace, which starts from your understood library and files results back with their sources. |
| Events and event photos | Shared albums, invitations, chasing people for pictures | Photos from one day are spread across everyone's phones. | Events that guests add to by QR code, combined into one record. |
| Digitizing old media | Conversion shops, one-off services | A one-time job, disconnected from the rest of your library. | Guidance to convert old film, tapes, and prints, keeping the original and the restored copy linked. |
| Printing and keepsakes | Photo-book sites | Manual assembly from folders of files. | Books and prints assembled from your library. |
| Legacy and memorials | Obituary pages, passwords in a drawer | Accounts and archives are lost or locked when someone dies. | An access plan for an heir, and living memorials built from relatives' own recollections. |

## Storage, in depth (planned)

Most cloud services are all-or-nothing: everything goes to one company, the same way. Tribe separates **where a file lives** from **what you do with it**. You decide per file, per folder, per collection, or per tribe. (A **tribe** is a private, invite-only group, such as a family. A **collection** is a set of files grouped for a purpose, such as a trip or a project.)

### Four levels of storage
1. **This computer only, never connected.** The file stays on your machine. It isn't uploaded, shared, or sent to any online AI. You can also mark files so AI never reads them, while they still appear in your library.
2. **On your computer, reachable from your own devices.** Your phone and TV can open, stream, and search it over an encrypted connection between your paired devices. Nothing goes to a company's cloud. It also works across devices on a home network with no internet.
3. **Peer storage inside a tribe.** A tribe has a shared collection. Members either mirror files from their own libraries or add them to tribe storage, which is shared space that someone contributes (a drive, or shared cloud space). Files can be streamed straight from whoever holds them, like seeding a torrent: anyone with a copy can serve it. Keeping a copy and sharing it out are separate switches. If someone leaves, files they only mirrored go with them, and a note records where they were.
4. **Cloud storage.** Optional storage with Tribe's own cloud (called TribeCloud) or your own provider, or both at once. It is private by default. Files are encrypted on your device before they leave, and you hold the keys. Online AI can't read those files until you say yes, for that collection only, and you can take it back.

Cloud and local mix freely. In one household or tribe, some members can use cloud storage and some their own computers, and everything still works together.

### Control, per file and per folder
- **Settings flow down.** A setting on a folder, collection, or tribe applies to what is inside it, and any file can override it. If you change a parent setting, Tribe lists the files that differ and asks whether to keep them as they are or change them too.
- **Leave in place, or keep a copy.** Tribe can read your files where they are, or keep its own independent copy, chosen per folder. Copies are checked with a fingerprint (a short code computed from a file's contents that proves two copies are identical). Tribe never deletes your source.
- **Every file shows where its copies live and how many exist,** including offline media you tell Tribe about, such as an archive drive on a shelf. Places you can't see appear as a plain "wall" that shows only a count, for example "this person has 3 copies".
- **Optional 3-2-1 backup.** Keep three copies on two kinds of storage, with one away from home, checked by fingerprint. Tribe warns you in plain words when a file has only one copy. Deletes are delayed and old versions are kept, so a mistake or malicious software that locks files can't spread to your backups.
- **Moved and renamed files are recognized** by what they are, not just where they sit. Reorganizing a drive doesn't lose any context.

### Auto-upload, and where it goes
- Phone photos and videos upload to the destination you choose: a specific folder or drive on your computer, another device, a tribe, or the cloud. It works like a dedicated auto-upload app, but the destination is yours to pick.
- Uploads can run live during an event, and over cellular if you allow it. "Wi-Fi only" is your switch. Big videos pause while the phone is in a data-saving mode.
- Uploads have no size limit beyond the space available at the destination. Big ones resume after interruptions and are checked by fingerprint.
- A batch drop folder takes everything you throw at it. Tribe reads it and proposes where things should go.
- Tribe only calls a photo safe to delete from your phone once it knows the photo is saved where you asked.

### How this differs from today's clouds
- Storage is a choice per file or folder, not one company's rule for everything.
- You can always see where every copy lives and whether a file is protected.
- Nothing has to leave your computer for the rest of Tribe to work. The cloud is optional and never required.
- Sharing doesn't require uploading to a third party. Files can stream directly between the people involved.
- You can leave. Everything exports as ordinary folders and plain-text files.

## Where it's going (planned)

Status: everything in this section is planned. None of it is built yet.

### A library that understands your life
- Every photo, video, document, and note in one place, read by AI models that run on your own computer. You pick which model handles reading, transcription, vision, and search, and you can swap it later.
- Ask in plain words: "find the videos with the blue car," "what did I decide about the house last spring," "everything I've saved about woodworking." Answers quote and link to the actual files, or say honestly that there isn't enough to answer.
- Long videos are summarized in chunks and joined into chapters, so a search can jump to the minute something happens.
- Ask can gather a topic into a collection, which you can review, share, or export with an index, transcripts, and descriptions that any outside AI can use.
- It stays fast at very large scale. Lists load only what is on screen, so a library of millions of files, tens of terabytes, still opens quickly.
- Tribe asks small questions when it's unsure ("Is this the same photo?", "Do you know this person?") instead of guessing. You can turn them down.
- Tribe learns from your corrections, so it gets more accurate over time.

### Bringing everything in
- Point Tribe at a folder or a whole drive. Moved and renamed files are recognized. Exact and near-duplicate files are grouped together and never deleted on their own.
- A failed file never stops a big transfer. Problem files go to a retry list, transfers resume after a restart, and you see what finished and what needs you.
- Built-in help for getting your data out of other services (notes apps, social accounts, old tapes) and into your library.
- A universal capture action: type a note, record a voice memo, or share a link, photo, or file from another app. Tribe transcribes it, files it, and connects it to the right projects, people, and events. Notes are files like any other, with a version history.
- With your permission, a personal archivist can pull in what you saved elsewhere (videos, bookmarks, articles) and keep it with the rest.
- Edits branch instead of overwriting, and a copy you edit stays private to you. When you add a file that looks like an edit or screenshot of one you already have, Tribe suggests the connection for you to confirm.

### Time, people, and places
- A timeline of what happened, strictly in date order and never an algorithmic feed. Old photos sit at the date they were taken, not the day they were added. A switcher shows your timeline, a person's, a group's, or a custom mix.
- A calendar for what's coming up, kept separate from the record of what's past.
- Events with their own history. Guests add photos by QR code, events can sit inside events (rehearsal, ceremony, reception), and everyone's pictures combine into one record.
- Suggested events: after an upload, Tribe proposes groupings. You accept or dismiss them, and nothing applies on its own.
- People as a first-class part of the library. Face recognition is optional, off by default, goes one face at a time, and never names anyone automatically. A confirmed link between two people is mutual and never grants access by itself. Connections on each file build a profile of each person.
- Places on a map, and how a place changed over the years.
- Memories: "one year ago" resurfacing across everything you own, with a "see less of this" control.

### Tribes: private groups for the people you share a life with
- A tribe is a private, invite-only group: a family, a circle of friends, a team, a club. It's never discoverable and never public.
- Join by an invite sent by text or email, or by a code. Both sides confirm they know each other before any file connects.
- Each tribe has a shared collection with subfolders, roles, polls, smaller chats, and a timeline of its own. Members mirror files from their libraries or add them to shared storage.
- An existing group chat can become a tribe. If two relatives start separate tribes (or family trees), a merge step combines them only when both agree, and everyone keeps their own files.
- Kid accounts are created and moderated by a parent, with limits on viewing, uploading, and messaging. The account passes to the child at 18.
- A shared family history and family tree tied to real photos, videos, and voices, so a child can ask "what was Dad like at my age?" and get an answer from the family's own record.
- Business, project, and community spaces on the same foundation, later.

### Messaging, calls, and sharing
- Messages work like ordinary texting, but files, events, and the calendar come from inside Tribe. Files stay where they live, and recipients can save their own copy. You can search your library from inside a chat, and every conversation can have a shared space next to it.
- Voice and video calls, one to one or in a group, with optional recording that everyone consents to. Recordings are saved to the tribe and transcribed. Calls keep running in a small window while you move around the app.
- Send any file at full quality and any size. No compressed photos, no attachment limits, and a link that works for people who don't have Tribe.
- Peer-to-peer streaming straight from each other's libraries, with no central server. "Peer-to-peer" means the people's own devices connect directly. It is encrypted and invite-only, with a relay fallback (a go-between that only carries encrypted data, used when a direct connection isn't possible) and per-folder control over what each person sees.
- Share a passage of a note or a clip of a long video without sharing the whole file. Access can be taken back later.
- Review what AI makes before it posts to a group, such as a recap video.
- Optional posts to the people you're connected to, like a holiday greeting. This is the only social-media feature Tribe keeps.
- Live streams for events, with recording.

### Every screen: TV, phone, computer
- A real app for each: computer first, then phone, then TV. All share one core, so they stay in step.
- TV: play your family's videos from your own drives. It has a scrollable memories feed in place of a folder tree, with folders and tribes one click away.
- Netflix-style profiles on shared devices like the family TV, with optional PINs. Mark files or folders so they never show on shared screens, and set rules for each TV.
- The phone does everything the computer does, with customizable tabs. It doubles as the TV remote and keyboard, and heavy jobs can run on your home computer.
- Ask for what you want: "make a montage of this year's best moments" builds it and plays it on the TV.
- Roku first, then the other major TV platforms.

### More ways to create
- Photo and video editing and generation through replaceable add-ons, including outside creative tools. The sources behind a creation are always kept.
- Photo books, family history books, and prints, assembled from your library.
- Family trivia and games generated from the family's own record.
- Exploratory: rebuilding places that matter in 3D from photos and video. It would show where each shot was taken and clearly separate documented evidence from AI guesses.

### Your AI context, owned by you
- Companies each build a picture of you inside their own products. Tribe flips that: your history, notes, and interests become a personal context that you own and keep.
- An optional personal profile that you choose to share with the assistants you authorize, so they know you without every provider keeping its own copy. Each assistant gets its own read and write permissions, and everything it adds is labeled with where it came from.
- A history of your conversations with assistants, kept in your library next to everything else.
- A connector so outside AI tools can search, capture, organize, and create inside Tribe. It uses standard connections: an API (a way for programs to talk to each other) and MCP (a common standard for connecting AI tools to apps). It comes with fine-grained permissions, approval for anything broad, and a full action history.
- Optional discovery: a short feed of developments tied to your own projects and interests, off until you turn it on.

### Open and extensible
- Plugins (add-ons) for readers, viewers, creative tools, and voice. Each is limited to what you allow, can be removed, and is checked, and any result it saves is marked with its source.
- Models download inside the app from pinned, checked sources. "Pinned" means locked to a specific version, and "checked" means its fingerprint is verified before use. A "check my PC" button suggests what will run well on your hardware.
- Tribe is planned to be downloadable directly from GitHub releases and from the usual app stores for each platform, so installing it works the way people already get apps. It is also planned to be open source at launch, with the code made public then.

### Runs anywhere, even offline
- A fully offline Tribe you can install on a PC or carry on a thumb drive, with the same library, search, and local AI. It works across devices on a home network with no internet.
- Cloud storage is optional and never required.

### For a lifetime, and beyond it
- Legacy access: you choose who inherits your library and what is never passed on. Nobody signs into your account. There is a waiting period and a second person who confirms, and the never-pass-on files are destroyed at handover.
- Living memorials that gather relatives' own recollections, with their names attached.
- Protection against failing drives, disappearing platforms, and abandoned accounts, so the library can outlast any one device or company.

## How it's built

Tribe is directed by WatovB ([@WatovB](https://github.com/WatovB)), the product owner. He does not write the code himself. He sets the direction, decides what gets built, and approves what ships.

The building is done by a squad of AI agents, all running on Grok:

- **Builder:** a Grok Build cloud agent that writes the code, one task at a time.
- **Orchestrator:** a Grok Bot that plans the work, writes each task, keeps the roadmap, and reports to WatovB.
- **Verifier:** a Grok Bot that tests every change on a clean copy, using copies of real files and never the originals, and reports pass or fail with evidence.
- **Security:** a Grok Bot that reviews every change for privacy and safety risks and checks the packages Tribe depends on.
- **Design:** a Grok Bot that reviews how each screen looks and behaves.
- **Research:** a Grok Bot that tracks new AI models and tools and studies how other apps solved similar problems.

No change lands until the verifier has passed it and the security review has cleared it.

Stack, at a high level: a Python backend, an encrypted local database (SQLite with SQLCipher), a React and TypeScript app, and local AI models that run on a consumer graphics card.

## History

- **Before 2025:** the idea was one the product owner carried for a good while: giving people meaningful access to the material they gather over a lifetime, and tools to understand, connect, and create from it, while they keep ownership of it.
- **Early 2025:** he began working out how to actually build it, first under the names Arvo and then Arcline, and then as Tribe in spring 2025. It widened from an archive into private connection and sharing. He has worked on it with AI for well over a year.
- **October 2026:** a reset around Oct 19 gave the project its current shape. A Grok Bot became product lead, with code still built by other AI coding sessions. The first target, set on Oct 21, was simple: make an account, add a folder, and see your files in the Library, Timeline, Search, and Events. On Oct 22 the product owner did exactly that for the first time.
- **Late October 2026:** building moved to cloud builder agents, with a squad of Grok Bots (verifier, security, design, research) checking each change before it merged. The exact switch date isn't recorded. It was about Oct 24.
- **Late November 2026:** after a pause, work restarted on Nov 28 with a full pass over the plans and a plugin layer for readers and models.
- **December 2026:** the controls for what Tribe reads shipped in two steps (Dec 1 and Dec 5). The "Your files" step (point Tribe at a whole drive, watch for changes, and track moved or copied files) was specified on Dec 5 and was in final verification as of Dec 7.

The source is private while Tribe is in active development. Code access is available on request.

## What works today

These are built and in use. "Reads" means Tribe extracts the text, speech, or descriptions inside a file so it can be searched.

- **A local account** on your own PC. Tribe's catalog (its private index of your files) is stored on that machine and encrypted after setup.
- **Add a folder.** Tribe lists what is there and fills in the Library and Timeline, with previews.
- **Reading controls.** You choose which kinds of files Tribe reads more deeply: documents, text in photos, and audio and video.
- **Search** over the text Tribe has already read.
- **Ask.** You type a question and get an answer that quotes your files, instead of making one up. If there isn't enough to answer, it says so.
- **Private by design.** The app listens only on your own computer. AI models download inside the app from pinned, checked sources.

Not built yet: everything in [Where it's going](#where-its-going-planned).

## What's next

**In final verification, not released yet:** pointing Tribe at a whole drive, watching for changes, and remembering a file if it is moved or copied.

**Planned next, in this order:** photo descriptions, notes, suggested events, an assistant connector, and then [Workspace](#the-goal-workspace-planned).

**Later:** phone and TV layouts, optional cloud storage, sharing, and tribes.

## Status

Active development, December 2026. Screenshots from a fresh test account with synthetic files will be added soon.
