# Tribe

Tribe is a local-first personal library for files, photos, and video. You point it at folders you already have. It leaves the originals alone, keeps a private catalog on your computer, and lets you browse, search, and ask about what it has read — including while offline.

This repository is an overview. The product source is private.

## Where it's going

Most people's lives are scattered across phones, old hard drives, cloud accounts, and AI chats. Tribe's goal is to bring all of it into one private place you own, understand what's in it, and let you make things from it.

- **Your whole life's library, understood.** Every photo, video, document, and note, read by AI that runs on your own computer. You'll be able to ask things like "find the videos with the blue car" or "what did I decide about the house last spring" and get answers that point back to the actual files.
- **Memories.** Like "one year ago" on your phone, but across everything you own, so old photos, files, and notes come back up on their own.
- **Your personal context, on your terms.** Tribe becomes the place your history with AI lives: past conversations from every assistant, plus a personal profile you choose to share with the assistants you authorize, so they actually know you without each company keeping its own copy.
- **Workspace.** Pull files together and create with AI side by side: photo and video editing, generation, and eventually full projects like films, all built from your own material.
- **Worlds.** Personal spaces you build from your library and share, like a photography gallery, a family history, or a fictional world.
- **Works anywhere, even offline.** A fully offline Tribe you can install on a PC or carry on a thumb drive, with optional cloud storage (TribeCloud) and sharing with family and friends later.
- **Open to other tools.** Plugins, plus a connector so outside AI agents can use your Tribe library with your permission.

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
