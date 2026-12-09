# ProfessionalVoice
Based on humanizer, this skill will help your prose sound warmer and more professional, using concrete examples instead of abstract buzzwords. 

A skill file that helps your LLM write and edit text so it reads plain, concrete and human, without the habits that make writing sound AI-generated.

Created by M. Newman.

## What it does
Writes first drafts from your notes, using only the facts you give it. Missing details become bracketed placeholders, not inventions.
Edits existing drafts while keeping your meaning, facts and structure. It changes the wording, not the content.
Avoids common AI habits, such as "not just X, but Y" contrasts, stock phrases like "pivotal" and "landscape," closing lines that repeat the paragraph, and forced groups of three.
Sets defaults for tone and length: warm, direct and professional; point first, with the reason in the same breath; edits stay within about 10 percent of the original length.
Flags what needs a human check, such as a claim without a source or a number that looks inconsistent.

## How to use it

Add ProfessionalVoice.md to your LLM as a skill or plugin. Then ask in plain language:

"Use Professional Voice to revise this draft: [paste draft]"
"Use Professional Voice to write a short email from these notes: [paste notes]"

No special prompting is needed. If you can't install skills, paste the contents of ProfessionalVoice.md into a chat first, then paste your draft and ask your LLM to follow the instructions.

## Use with Humanizer (optional)

This skill sets the target voice. Humanizer by Siqi Chen is a separate, MIT-licensed skill that removes AI tells. If you have both, Claude can run Humanizer after this skill for a second pass. Professional Voice works on its own without it, and nothing from Humanizer is copied into this repository.

## Your own voice

If you give your LLM a sample of your own writing, such as a past email or memo, it matches that sample where it differs from this file.

## Limits
It cannot check facts. Review every number, name and claim before you send or publish.
It will not invent details, so drafts from thin notes will contain placeholders for you to fill.
The length and sentence-length figures are defaults. Change them in SKILL.md to suit your team.
License

## MIT. See LICENSE. Copyright (c) 2026 M. Newman.
