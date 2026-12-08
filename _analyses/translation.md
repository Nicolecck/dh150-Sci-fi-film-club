---
title: How Does Theodore’s Dialogue Translate into Chinese?
task_type: Translation
artifact: Her (2013)
tool: MyMemoryTranslator and Sentence-BERT (all-MiniLM-L6-v2)
prompt_settings: >-
  The selected dialogue was translated from English to Simplified Chinese and
  back to English over five generations using MyMemoryTranslator. Semantic
  similarity was measured using cosine similarity with the all-MiniLM-L6-v2
  model.
manual_approach: >-
  I manually translated the original dialogue from English to Chinese and back
  to English. I then compared the original and manually translated text using
  cosine similarity to evaluate how well the original meaning was preserved.
manual_result: She is not a thing. She is bigger than that.
ai_result: She is more than just an object. She is much more than that.
metric: >-
  Cosine similarity: Manual back-translation = 0.8340, AI back-translation
  (Generation 1) = 0.7492, AI back-translation (Generations 2–5) = 0.7086.
norm: >-
  The original English dialogue serves as the reference for comparison. A cosine
  similarity score of 1.0 would represent identical embeddings. The manual
  translation score of 0.8340 serves as a human baseline for evaluating the
  automated translation.
guardrails: >-
  We limit repeated translations to reduce changes in meaning. We also compare
  translated dialogue with the original text and use human review to ensure
  grammatical accuracy, emotional tone, and intended meaning are preserved
  before publishing translations in the archive.
verdict: Ready with guardrails
---
The automated translation preserved the general meaning of Theodore’s dialogue but changed some of its emotional nuances. For example, the phrase “one thing” became “an object,” shifting the emphasis toward Samantha’s identity as an artificial being. The manual back-translation achieved a higher semantic similarity score, even though its wording was less natural. Therefore, these results suggest that automated translation can improve accessibility in digital archives, but human review is still necessary to preserve the original meaning and emotional context.
