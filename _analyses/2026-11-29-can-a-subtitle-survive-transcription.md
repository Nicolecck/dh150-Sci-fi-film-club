---
title: How Accurately can AI Read Film Subtitles?
task_type: Transcription (OCR)
artifact: The Terminator
tool: Tesseract 5.3.4 and Google gemini-4-neon
prompt_settings: >-
  We gave both tools the same ten subtitle images. We set Tesseract to read each
  image as one block of English text. We asked Gemini, “Transcribe only the
  visible subtitle. Preserve spelling, capitalization and punctuation. Return
  only the text on one line without explanation.”
manual_approach: >-
  We read the subtitles in all ten screenshots and checked each line of the
  draft transcript against the screen.
manual_result: >-
  The officer’s answer to “Could I see her, please?” takes up two subtitles. The
  first reads “No.” The second reads “Can’t see her.”
ai_result: >-
  Gemini matched all ten subtitles. Tesseract matched three and left both parts
  of the officer’s answer blank.
metric: >-
  We counted how many subtitles matched in full. We also counted the edits
  needed to correct each transcript, first by word (46 words in total) and then
  by character (220 characters).
norm: >-
  We counted a subtitle as an exact match when the wording, capitalization and
  punctuation matched the screen. We ignored differences in spacing, line breaks
  and apostrophe style.
guardrails: >-
  Before publishing, we would check each line against its screenshot, including
  any that the tool left blank. We would replay the scene to confirm who spoke
  each line before adding speaker names.
verdict: Ready with guardrails
---
Both tools correctly transcribed “I’ll be back.” Someone searching our archive for that line could find the scene through either transcript. Someone searching for “Can’t see her.” would only find it through Gemini’s. Tesseract omitted both “No.” and “Can’t see her.” Without these replies, the officer appears to be explaining a delay, and the Terminator’s persistence after being refused becomes less apparent.

We noticed that both missing subtitles appeared in black text on a white background, a style used for the officer’s dialogue. The Terminator’s dialogue appeared in white text on black. Tesseract correctly transcribed two other white-background subtitles, Tesseract correctly transcribed two other subtitles with white backgrounds, leaving us unsure whether the background color played a role in these errors. However, because the subtitle styles distinguish the speakers, transcription errors could affect how fully each side of the conversation is represented in our archive.

We would use Gemini to produce an initial transcript and verify each line against the original clip. We would also add speaker names, since the camera sometimes shows the officer while the Terminator is speaking. For a collection about human–AI relationships, knowing who said what is just as important as preserving the words themselves.