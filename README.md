# ScopeSpark

**Team:** NeuroForge  
**Participant:** Bhuvaneshwari M  
**Hackathon:** CodeAstra India 2026  

ScopeSpark is a browser-based project-scope clarification prototype. Paste a client request to organise detected information into confirmed requirements, unclear wording, exclusions, missing decisions, questions, proposed assumptions, deliverables and an editable project brief.

## Run locally

1. Download `index.html`.
2. Open it in a modern browser such as Chrome.
3. Paste a client request or choose a sample request, then select **Analyze request**.

The app is a static single-page HTML/CSS/JavaScript prototype. It does not require a backend or API key. PDF export uses jsPDF from a CDN, so internet access is required for that dependency. Google Fonts are also loaded from a CDN.

## Current implementation

- Rule-based JavaScript analysis; no LLM is called in this version.
- Request text is analysed in the browser and is not sent to an application backend.
- Draft recovery uses browser `localStorage` on the same browser/device.
- Exports: PDF, Markdown and JSON.
- Project types: Website, App/software, Design and Other.

## Important limitations

- Rule matching can miss unusual wording, nuanced context or complex multi-sentence contradictions.
- Pattern coverage is primarily English.
- Drafts are not synced between devices. Clearing browser data can remove the saved draft.
- PDF export depends on the external jsPDF CDN and has character/font limitations.
- There is no Python Flask backend, LLM API integration or MongoDB connection in the Round 2 prototype.

## Round 3 roadmap

1. **Client-Reply Loop:** map client replies to open questions, verify reply evidence, flag contradictions and update the brief with a change history.
2. **Conflict/Risk Detector + Scope Clarity Score:** identify contradictions and scope risks, explain them, and show a transparent 0-100 readiness indicator.
3. **Promise Check + Client Agreement:** separate “You will get”, “You will not get” and “Still to decide”, then provide a reviewable client acknowledgement.
4. **AI Assist:** add an optional LLM-backed analysis path through a separate Flask backend. Keep the API key server-side; verify every generated fact against the source quote; fall back to the rule-based engine if the API is unavailable. This addresses the LLM API component in the original proposal.

## GitHub Pages deployment

Upload `index.html` to the repository root, then open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose branch **main** and folder **/(root)**, then save. The published URL usually follows `https://YOUR-USERNAME.github.io/scopespark/`. Test the actual URL in a private/incognito window before submitting.

## Honesty note

This prototype is rule-based, not AI-powered. It should not be described as using an LLM until the Round 3 AI Assist integration is implemented and tested.
