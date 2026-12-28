# WhatsApp Transcriber: spec

Last updated: 2026-12-28

## Purpose

Turns a WhatsApp chat export into one readable text file, with voice messages typed out in the right places.

## Status

No longer used or developed by its author since December 2026. It is kept for reference and is free to use under its licence.

## What it does

- Opens a WhatsApp `.zip` export or a folder.
- Transcribes voice messages on the PC, in more than 30 languages.
- Reuses transcripts that already exist, so a second run is quick.
- Merges several exports in date order, with a summary at the top.

## How it works

- One Python desktop app, `transcriber.py`.
- It uses `faster-whisper`, or `openai-whisper` if that is missing. A graphics card makes it faster.
- FFmpeg must be installed. Chats stay on the PC and must never be committed.

## Updating and releasing

There is no release step. Pull the latest code and run `python transcriber.py`. The default branch is `master`.

## Known limits

- Transcripts can contain mistakes, especially with background noise.
- It is slow without a graphics card.
- WhatsApp may change its export format.
- There are no automated tests.

## What's next

Nothing planned.
