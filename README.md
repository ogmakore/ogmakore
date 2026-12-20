# Ogmakore

**Your Mac. Your AI.**

Ogmakore is a local-first AI app for Mac. The idea is to keep everyday chat simple while giving research and document work their own space, with sources and the output visible alongside the conversation.

[Ogmakore website](https://ogmakore.com/) · [Architecture](ARCHITECTURE.md) · [Validation](VALIDATION.md) · [Changelog](CHANGELOG.md)

## Product demos

[![Ogmakore Mac product preview: a question about a PDF and an answer](ogmakore-mac-preview.webp)](https://ogmakore.com/mac)

**[Watch the Mac demo](https://ogmakore.com/mac)** · [See the iPhone preview](https://ogmakore.com/mobile#iphone-film)

These are product previews, not recordings of the 3.4.1 release qualification. For test evidence, see [Validation](VALIDATION.md).

## Why I’m building it

I wanted a Mac app that could work with local models without making me pick a model for every question, and that treated research and documents as work I could inspect and revise, not just another chat response. I also wanted to see how far I could take that experience on an older Intel Mac, not only on Apple silicon.

## What to look at first

The best example is a small document revision: produce a two-page report from a test document and a public source, shorten only the second page, then open both exported PDFs to compare them. In the release-candidate controller test, page one stayed unchanged, page two got shorter, and restoring the original produced the original PDF bytes.

That’s evidence for the document pipeline, not a claim that the full Mac interface has passed the same test. [See the validation status](VALIDATION.md).

## Current status

**Ogmakore 3.4.1 is a release candidate, not a public download.** Native qualification on Apple silicon and Intel/Ventura, plus signing and notarization of the installer, are still pending. The website and the Mac app have separate release schedules.

**Download: coming soon.** The signed and notarized Mac installer will be linked from the [Ogmakore website](https://ogmakore.com/) after validation. There is no public DMG to download yet.

This repository contains product documentation and release notes. The application source is not published here.

Built by Pierre Fourrier.
