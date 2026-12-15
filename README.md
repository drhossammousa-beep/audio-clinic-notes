<img src="assets/icon.svg" alt="" width="72" align="right">

# Audio Clinic Notes

**An AI documentation assistant for physiotherapy and orthopaedic clinics. The clinician dictates the examination (Egyptian Arabic, English or both) or uploads a photo of a handwritten sheet, and gets back a structured SOAP examination sheet to review, confirm and export.**

🎙️ **Audio extraction** · 📷 **Document extraction** (handwritten or typed) · ✅ **Clinician review before anything is final**

> **Case study.** This repository presents the project. The application code is private; a live demo and a code walkthrough are available on request. Screenshots use fictional patient data.

![Workspace](docs/images/workspace.png)

---

## The problem

I'm a physiotherapist. In my clinical work, examination notes are written by hand and then typed into the clinic system on a laptop. The system has no AI support, so every examination costs a long time at the keyboard, time that is taken from patients or added to the end of the day.

Yet the clinician already *says* most of the examination out loud. The time goes into re-entering information that already exists in spoken or handwritten form.

## The solution

Audio Clinic Notes turns what the clinician says or wrote into the structured sheet they would otherwise type, so **typing becomes reviewing**.

1. **Capture:** record the examination, upload an audio file, or photograph a handwritten or typed sheet.
2. **Transcribe / read:** speech and handwriting become text that the clinician can check and correct.
3. **Extract:** AI fills a standardized SOAP sheet for orthopaedic and physiotherapy examination: history, pain (VAS), red flags, ROM, muscle strength, special tests, outcome measures, assessment and plan.
4. **Review:** anything unclear is flagged *Needs Review* with the exact words behind it; anything that was not said stays *Not Mentioned*.
5. **Confirm and export:** the clinician confirms, then exports a Word document, or sends the sheet to the clinic's own system. The connection is a small n8n workflow per clinic (see below).

### From a handwritten sheet

<table>
<tr>
<td width="32%"><img src="docs/images/handwritten-sample.jpg" alt="Photo of a handwritten examination sheet (fictional patient)"></td>
<td><img src="docs/images/sheet-from-photo.png" alt="The page read into the transcript and extracted into the SOAP sheet"></td>
</tr>
<tr>
<td><sub>Input: photo of a handwritten sheet</sub></td>
<td><sub>Output: the page read into text, then extracted into the SOAP sheet</sub></td>
</tr>
</table>

### Review before anything is final

![A struck-through word flagged for review, with the exact text behind it](docs/images/review-flag.png)

![Special tests, functional assessment and outcome measures](docs/images/sheet-tables.png)

![Confirmed sheet and Word export](docs/images/confirm-export.png)

## One app, two clinics

Every clinic keeps its records somewhere different, so the app does not talk to any clinic system directly. It sends the reviewed sheet to a secured webhook, and a small **n8n workflow** per clinic puts it where that clinic needs it. Two clinics are set up this way.

| | **Clinic A: Odoo** | **Clinic B: Google Drive** |
|---|---|---|
| Where the record lives | Odoo-based clinic system, with an examination sheet per visit | One Word file per patient in the clinic's Drive folder |
| How the patient is identified | Two identifiers typed by the clinician (sheet serial and patient number) | The patient number from the clinic's practice software, typed by the clinician |
| What the app sends | The reviewed sheet as structured fields | The finished Word file |
| What the workflow does | Finds the one matching sheet and **fills only the fields that are still empty** | Saves the file as `patient-number.docx`. If it already exists it is **never overwritten**, because that file holds the session log |
| If something is wrong | Rejects an invalid payload; refuses when no sheet or more than one sheet matches | Rejects an invalid payload; answers `file_exists` for a duplicate |

### Clinic A: Odoo

![n8n workflow for the Odoo clinic](docs/images/n8n-odoo-workflow.png)

<sub>The same workflow in the n8n editor:</sub>

![The Odoo clinic workflow in the n8n editor](docs/images/n8n-odoo-canvas.png)

### Clinic B: Google Drive

![n8n workflow for the Google Drive clinic](docs/images/n8n-drive-workflow.png)

<sub>The same workflow in the n8n editor:</sub>

![The Google Drive clinic workflow in the n8n editor](docs/images/n8n-drive-canvas.png)

### The Word file for Clinic B

The clinic logs every session in the same file, so the exported Word document ends with a **Session Log** page: a table with numbered rows and empty columns for date, session notes and therapist.

![Examination sheet and the Session Log page of the Word export (fictional patient)](docs/images/word-export.png)

### Safety choices in the connections

- **The patient name never reaches the AI.** The clinician types it by hand; the assistant does not read names or ID numbers.
- **Secret header on every webhook**, a separate secret per clinic, and HTTPS only.
- **Nothing is overwritten:** Clinic A fills empty fields only; Clinic B refuses to replace an existing file.
- **No execution data is stored** in n8n, because the Clinic B payload contains the patient's Word file.
- **Confirmation first:** the clinician must confirm the sheet and approve each upload.
- Real patient data is used only with the clinic's written permission. The screenshots and diagrams here use fictional data and generic names.

## Design choices

- **The clinician stays the author.** AI output is a draft; the sheet cannot be confirmed while anything is flagged.
- **Never guess.** Missing information stays empty; negative findings and diagnoses are recorded only when stated.
- **Built for how clinicians actually talk and write:** Egyptian Arabic mixed with English terms, abbreviations and handwritten notes.
- **Privacy by design.** The tool stores no patient data; the clinic's own system or Drive remains the record.
- **Works on computer, tablet and phone.**

## My role

Concept, clinical design of the SOAP examination sheet, product and workflow design, AI prompt and safety design, and building and testing the prototype end to end.

## Tech stack

React · TypeScript · TanStack Start · Tailwind CSS · Supabase · LLM speech-to-text, vision and structured extraction (OpenAI / Google Gemini) · Word export · n8n workflows (webhook, Odoo API, Google Drive API) · automated tests. Built with [Lovable](https://lovable.dev) plus hand-written and reviewed code.

## Status

Working prototype, tested with fictional patients. The Odoo connection (Clinic A) has been tested end to end with fictional examination data, with the clinic's permission. The Google Drive connection (Clinic B) is built and is being tested with a demo Drive before it is shown to the clinic. Next: validation on real handwriting and real clinic audio.

**Code and live demo available on request.**

---

**Author:** Hossam Mousa: physiotherapist and data analyst, completed the *AI in Healthcare* course at AUC, working towards health informatics.

© 2026 Hossam Mousa. All rights reserved.
