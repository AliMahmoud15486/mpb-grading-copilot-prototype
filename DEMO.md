# Live Demo Access

The AI Grading Co-pilot lives on **Bolt.new**, not GitHub Pages — Bolt is where the conversational UI was built and is currently hosted.

## To update the demo URL

1. Open your deployed Bolt.new project for the Grading Co-pilot.
2. Copy its public URL.
3. Edit [`README.md`](README.md) — find the line near the top:
   ```
   **Live demo:** [add your Bolt.new deployment URL here]
   ```
   Replace with the actual URL formatted as a markdown link, e.g.:
   ```
   **Live demo:** [bolt.new/p/xxxxxx](https://bolt.new/p/xxxxxx)
   ```
4. Commit + push — the GitHub repo page updates immediately.

## Why isn't the demo hosted in this repo?

Bolt.new is the JD-stated tool used to build the UI conversationally — it's deliberately part of the prototype's stack story. Re-hosting the same React UI on GitHub Pages would just duplicate Bolt's deployment without adding anything.

This repo is the **portfolio + provenance** for the prototype: README, architecture, build guide, reference photo set, sample inputs. The Bolt.new URL is the **runtime**.

## During the interview window

The demo endpoint and the n8n workflow behind it are live for MPB's interview process. After that window closes, the Bolt.new deployment and the n8n webhook will be rotated; this README link will be updated to point to a recorded walkthrough instead.
