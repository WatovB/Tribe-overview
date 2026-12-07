# Tribe

Tribe is a local-first personal library for files, photos, and video. You point it at folders you already have. It leaves the originals alone, keeps a private catalog on your computer, and lets you browse, search, and ask about what it has read — including while offline.

This repository is an overview. The product source is private.

## Where it's going

Today, a family's life is scattered: photos stuck on old phones, videos on a hard drive in a closet, documents in email, memories in group chats where every photo gets compressed. Sharing a full-quality video means fighting text-message limits, email size caps, or a cloud link that expires. Tribe's goal is to replace all of that with one private system you own. It combines peer-to-peer sharing, Plex-style streaming, messaging, and on-device AI that understands your files.

### Your library, understood
- Every photo, video, document, and note in one place, read by AI that runs on your own computer, not someone else's server.
- Ask in plain words, like "find the videos with the blue car" or "funny moments from this year", and get answers that point back to the real files.
- Memories: "one year ago"-style resurfacing across everything you own, not just your camera roll.
- You choose where each file or folder lives: only on this computer, reachable from your other devices, or backed up to optional cloud storage (TribeCloud).
- Phone auto-upload that sends new photos and videos straight to the drive or folder you pick.

### Tribes: private groups for the people you share a life with
- A tribe is a private, invite-only group, like your family or a circle of friends. It's never public and never discoverable.
- Invite people by text, email, or a code, and both sides verify each other before anything is shared.
- Inside a tribe: shared libraries, smaller group chats, and calls with the members you choose.
- An existing group chat can become a tribe. Members can contribute storage, and simple moderation keeps things agreed as the group grows.
- Kid accounts with sensible limits, so the younger ones can browse family history safely.
- A shared family history and family tree, with a merge flow for when two relatives build the same one.

### Sharing that just works
- Send any file at full quality and any size: no blurry text-message photos and no email attachment limits.
- Share links that work even for people who don't have Tribe.
- Peer-to-peer, encrypted streaming straight from each other's libraries, with no central server, a relay fallback when needed, and per-folder control over what each person can see.

### Your TV, your phone, every screen
- Open Tribe on your TV and play family videos instantly from your own drives, with YouTube-like custom thumbnails and a scrollable memories feed.
- Netflix-style profiles on shared devices like the family TV or PC, with optional PINs. You can mark files that never show on shared screens.
- A phone app that does everything, including a built-in TV remote. Say "make a montage of this year's best moments" and it plays on the TV.
- Roku first, then the other major TV platforms.

### Create with your own material
- **Workspace:** pull files together and create with AI side by side, from photo and video editing to generation, and eventually full projects like films.
- **Worlds:** personal spaces built from your library, like a photography gallery, a family history, or a fictional world, shared with your tribe.

### Your AI context, owned by you
- One place for your history with AI: past conversations from every assistant, kept in your library.
- A personal profile you choose to share with the assistants you authorize, so they actually know you, without each company keeping its own copy.
- A connector and plugins so outside AI tools can work with your Tribe library, only with your permission.

### Runs anywhere, even offline
- A fully offline Tribe you can install on a PC or carry on a thumb drive.
- Private by design: originals are never changed, the AI runs locally, and nothing leaves your devices unless you choose to share it.

## What works today

- A local account on your own PC, with the catalog stored on that machine and encrypted after setup
- Add a folder: Tribe lists what is there and fills in the Library and Timeline, with previews
- Reading controls: you choose which kinds of files Tribe reads more deeply (documents, text in photos, audio and video)
- Search over the text Tribe has already read
- Ask answers that quote that text, instead of inventing one
- The app listens only on your computer. Models download in the app from pinned, checked sources

## What's next

In final verification, not released yet: pointing Tribe at a whole drive, watching for changes, and remembering a file if it is moved or copied.

Planned: photo descriptions, notes, suggested events, an assistant connector, and Workspace. Phone and TV layouts, optional cloud, and sharing come later.

## How it's built

Tribe is directed by [WatovB](https://github.com/WatovB), the product owner, working with a squad of AI agents: a builder, a verifier, security, design, research, and an orchestrator. He does not write the code himself. The whole squad runs on Grok: the builder is a Grok Build cloud agent, and the verifier, security, design, research, and orchestrator are Grok Bots. Changes go through a verifier gate and a security review before they land.

Stack, at a high level: a Python backend, SQLite / SQLCipher, a React and TypeScript app, and local models on a consumer GPU.

## Status

Active development, December 2026. Screenshots from a fresh test account with synthetic files will be added soon.
