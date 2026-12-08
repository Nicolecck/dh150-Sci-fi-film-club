---
title: Can AI Capture Both Sides of a Conversation?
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
Both tools got “I’ll be back.” right. Someone searching our archive for that line could find the scene with either transcript. Someone searching for “Can’t see her.” would only find it with Gemini’s. We chose this scene because of the exchange between the Terminator and the officer. The officer’s reply matters to our collection just as much as the line the film is famous for.

When we read Tesseract’s transcript in order, the Terminator asks to see Sarah Connor and the officer explains that she’s making a statement. It sounds as though the officer is asking him to wait. In the film, the officer has already said no. That changes how we hear the Terminator’s next question, “Where is she?” He keeps asking about Sarah even after the officer has turned him down.

Tesseract also read the “I” in “Could I see her, please?” as a vertical line. We could still understand the request. In our exact match score, that small error counted as much as losing “No.” altogether. We would use Gemini’s transcript as a starting point for this scene and check who says each line against the clip. The camera is on the officer when the Terminator asks to see Sarah. A speaker label would help a visitor reading the transcript follow who asks, who refuses and who keeps asking.