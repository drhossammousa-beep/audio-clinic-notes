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
5. **Confirm and export:** the clinician confirms, then exports a Word document. Sending the note to the clinic's system is the next step.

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

## Design choices

- **The clinician stays the author.** AI output is a draft; the sheet cannot be confirmed while anything is flagged.
- **Never guess.** Missing information stays empty; negative findings and diagnoses are recorded only when stated.
- **Built for how clinicians actually talk and write:** Egyptian Arabic mixed with English terms, abbreviations and handwritten notes.
- **Privacy by design.** The tool stores no patient data; the clinic's own system remains the record.
- **Works on computer, tablet and phone.**

## My role

Concept, clinical design of the SOAP examination sheet, product and workflow design, AI prompt and safety design, and building and testing the prototype end to end.

## Tech stack

React · TypeScript · TanStack Start · Tailwind CSS · Supabase · LLM speech-to-text, vision and structured extraction (OpenAI / Google Gemini) · Word export · automated tests. Built with [Lovable](https://lovable.dev) plus hand-written and reviewed code.

## Status

Working prototype, tested with fictional patients. Next: validation on real handwriting and real clinic audio, and integration with clinic systems.

**Code and live demo available on request.**

---

**Author:** Hossam Mousa: physiotherapist and data analyst, completed the *AI in Healthcare* course at AUC, working towards health informatics.

© 2026 Hossam Mousa. All rights reserved.
