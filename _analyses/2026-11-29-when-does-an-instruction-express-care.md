---
title: "\tWhat Gets Lost When AI Summarizes Conversation?"
task_type: Natural language processing
artifact: "2001: A Space Odyssey"
tool: Gemini 4 Neon
prompt_settings: >+
  Summarize the following film dialogue in at most MAX words for a digital
  archive visitor. Use only information supported by the transcript. Return only
  the summary. We used caps of 25, 50, and 100 words.

manual_approach: >-
  One student selected five details from the HAL and Dave exchange. We scored
  each summary against those details, giving one point when it preserved the
  meaning. We refined the scoring criteria after reviewing the summaries.
manual_result: >-
  HAL remarks that Dave’s sketches have improved, asks a personal question, asks
  about Dave’s second thoughts, expresses suspicion about the mission, and
  mentions Moon rumors.
ai_result: >-
  Gemini returned summaries of 24, 45, and 96 words. All three kept HAL’s
  confirmation that he was working on a psychology report. Only the longest
  mentioned that Dave’s sketches had improved and that HAL asked a personal
  question.
metric: 25-word cap — 2/5 (40%). 50-word cap — 3/5 (60%). 100-word cap — 5/5 (100%)
norm: >-
  The transcript is the reference for factual claims. The five details reflect
  one student's judgment of what an archive visitor should learn from the
  exchange.
guardrails: >-
  Use the same transcript and prompt at each length. Change only the word cap.
  Check each summary against the dialogue for omissions and for who raises each
  concern.
verdict: Ready with guardrails
---
| Word cap | Actual words | Notes improved sketches | Asks a personal question | Voices suspicion | Asks about Dave’s doubts | Mentions Moon rumors | Retention |

|---|---:|---|---|---|---|---|---:|

| 25 | 24 | No | No | No | Yes | Yes | 2/5 |

| 50 | 45 | No | No | Yes | Yes | Yes | 3/5 |

| 100 | 96 | Yes | Yes | Yes | Yes | Yes | 5/5 |

All three summaries mention the sketches. The longest also preserves HAL’s remark that Dave has improved. All three mention Moon rumors, and the longest specifies what the rumors were about. The request to see Dave’s work disappears. Even the longest summary says HAL asks a personal question and leaves out his request for permission. Together these omissions make the conversation sound more direct. The dialogue gives HAL small social gestures that help explain why he sounds like a familiar colleague.

All three summaries keep HAL’s confirmation that he is working on a psychology report. That ending gives visitors a reason to consider how his questions about the mission relate to his job aboard the spacecraft. The shortest summary compresses several topics together and makes it sound as though Dave’s doubts concern the rumors, security, and hibernating doctors. In the transcript HAL raises those details himself, and Dave gives an uncertain response.

I would use these summaries as drafts for an archive description. A curator should verify who raises each concern and restore the conversational gestures that matter to the exhibit. The scores show how much of one curator’s benchmark survives across these three outputs from a single scene.