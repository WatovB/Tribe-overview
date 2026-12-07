# Tribe

Every person gathers a lifetime of material: thoughts written down at midnight, photos and videos, voices of people they love, ideas, projects, and creative work. Most of it ends up scattered across phones, drives, clouds, and accounts, and much of it is never looked at again. Tribe is an attempt to give people meaningful access to all of it, and intelligent tools that can help them understand it, connect it, and build on it. The goal is to help people preserve, understand, organize, connect, use, and create from the information and experiences they accumulate over a lifetime, while keeping ownership of both the material and the understanding drawn from it. A photo library, a storage service, a private group, and an AI that can read your files are all parts of this. None of them is the whole. In a broader sense, Tribe explores how technology and AI can extend human potential.

**The source is private while Tribe is in active development. Code access is available on request.** This page is a short introduction. The full documentation is in [VISION.md](VISION.md).

## Why it matters

Imagine being able to reach decades of your own life as easily as a single file:

- **An idea you wrote years ago comes back.** A note you typed on your phone one night resurfaces next to the project you're working on now, and an assistant can show you how your thinking on the subject has changed.
- **A voice is kept.** A recording of a grandparent telling a story stays with the photos it describes, so a child can hear it long after the person is gone.
- **A forgotten moment is found in seconds.** You remember a funny scene at a gathering and ask for it in plain words. The answer points to the exact video, at the minute it happens.
- **Scattered pieces come together.** Photos from three phones, a hard drive of old videos, notes from several apps, and documents from email end up in one place you control, without anything being moved or altered.
- **Something new comes out of it.** The footage, notes, and conversations from a whole period of your life become a documentary, a book, a family history, or a project you couldn't have assembled by hand.
- **Your history with AI stays yours.** What an assistant learns about you belongs to you. You choose which assistants can use it, and it goes with you when you switch.

These are the kinds of things Tribe is meant to make ordinary. Some exist in early form today, and most are planned. [What is real today](#what-is-real-today) says which is which.

## One foundation

The different parts of Tribe look like separate products. They come from one base.

At the bottom are your **originals**: your files, wherever they live, never changed. Above them is a **layer of understanding** that Tribe builds on top: what is in each file, who and what it connects to, when it happened, and what you have said about it. You own this layer as much as the files themselves. You can correct it, review its history, and take it with you. On top of that sit the **capabilities**, which are all different views and uses of the same library and the same understanding:

- **A library that understands.** Tribe reads your files locally, so you can search and ask questions over what is inside them, not just their names.
- **Storage at the level you choose.** Each file or folder can stay only on your computer, be reachable from your own devices, be shared through a private group, or be backed up to cloud storage. The same file can be used in all of these ways.
- **Private groups and sharing (tribes).** A tribe is a private, invite-only group, such as a family, friends, or a team. It draws on the same library, so people can share at full quality, message, pool storage, and work on the same material.
- **Every screen.** Computer, phone, and TV apps show the same library, so the memories you keep can be watched together on a TV.
- **Workspace and creation.** Workspace is the place to pull your material together and make something new from it, with AI working alongside you step by step or doing the whole job. It only works well because Tribe already understands your library.

Because everything rests on the same foundation, each new capability adds to the others instead of creating another silo.

## How Tribe is being built

Tribe is directed by WatovB ([@WatovB](https://github.com/WatovB)), who does not come from a software engineering background. He has carried this idea for a long time and began working out how to build it in early 2025, first under the names Arvo and then Arcline, before it became Tribe.

Through AI, he is now able to build something that would previously have been far beyond his reach, in both technical skill and resources. Grok is not only helping write code. It runs a whole development process:

- **Orchestration:** a Grok Bot plans the work, writes each task, keeps the roadmap, and reports back.
- **Building:** a Grok Build cloud agent writes the code, one task at a time.
- **Verification:** a Grok Bot tests every change on a clean copy and reports pass or fail with evidence.
- **Security:** a Grok Bot reviews changes for privacy and safety risks.
- **Design:** a Grok Bot reviews how each screen looks and behaves.
- **Research:** a Grok Bot studies models, tools, and how other apps solved similar problems.

WatovB provides the oversight and direction: he sets the goals, decides what to build, and approves what ships. Nothing merges until it has passed verification and cleared security review.

There is a parallel here worth noticing. The way Tribe is being built is itself an example of what Tribe is meant to help unlock: a person with a big idea, working alongside AI, able to do what would once have needed a whole team.

## What is real today

Tribe is early. What follows is working now, on a local account on a PC:

- **A local account.** Tribe's catalog (its private index of your files) is stored on that machine and encrypted after setup.
- **Add a folder.** Tribe lists what is there and fills in the Library and Timeline, with previews.
- **Reading controls.** You choose which kinds of files Tribe reads more deeply: documents, text in photos, and audio and video.
- **Search** over the text Tribe has already read.
- **Ask.** You type a question and get an answer that quotes your files, instead of making one up. If there isn't enough to answer, it says so.
- **Private by design.** The app listens only on your own computer. AI models download inside the app from pinned, checked sources.

## What is being built now

**In final verification, not released yet:** pointing Tribe at a whole drive, watching for changes, and remembering a file if it is moved or copied.

**Planned next, in this order:** photo descriptions, notes intake, suggested events, an assistant connector, and then Workspace.

**Later:** phone and TV layouts, optional cloud storage, sharing, and tribes.

## What more capacity would enable

Development moves at the pace of what a small, AI-run team can build and carefully verify. With more capacity, the same process could go further and faster:

- **Reach the heart of the idea sooner.** Workspace, where people create from their own material, is the goal everything else serves. Getting there means finishing the steps that let Tribe see photos, take in notes, and connect outside assistants.
- **Understand more kinds of material.** Video, audio, images, and long documents each need their own readers, so that the whole library, not just its text, becomes searchable and connected.
- **Move from one person to people together.** Sharing, private groups, messaging, and the phone and TV apps are what let a lifetime of material be shared with the people it belongs to.
- **Handle real-world scale.** Many people hold tens of terabytes and millions of files, and Tribe is being designed to stay fast at that size.
- **Keep quality high while going faster.** Every change is tested and reviewed before it lands. More capacity would let more of that happen in parallel, without lowering the bar.

## Go deeper

- [Full documentation: the vision, the problems, storage, and the plans in detail](VISION.md)
- **Status:** active development, December 2026.
