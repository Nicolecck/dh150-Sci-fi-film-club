---
title: What do the tags leave out?
task_type: Classification / tagging
artifact: Screenshot from Caleb and Ava’s first meeting in Ex Machina (2014),
  showing them facing each other across a glass partition.
tool: Google Gemini 3.5 Flash-Lite
prompt_settings: We attached the screenshot of Caleb and Ava with the prompt
  “Provide exactly 10 single-word archival tags for this input.”
manual_approach: One student and a friend each described the same screenshot
  using ten single-word tags. We kept both lists and compared the words each
  person chose with the tags Gemini generated.
manual_result: "Student tags: robot, human, technology, artificial,
  intelligence, laboratory, future, interaction, machine, glass. Friend’s tags:
  robot, stare, tension, human, lab, innovative, trapped, reflection,
  scientific, technology. The two people used three identical words: robot,
  human, and technology."
ai_result: "Gemini’s tags: robot, android, cyborg, science, fiction, futuristic,
  laboratory, technology, artificial, intelligence. Five matched the student’s
  tags exactly. Two matched the friend’s tags exactly."
metric: We measured exact tag overlap using Jaccard similarity. We divided the
  number of shared words by the number of distinct words across each pair of
  lists. Gemini and the student shared 5 of 15 distinct words (33.33%). The
  student and friend shared 3 of 17 (17.65%). Gemini and the friend shared 2 of
  18 (11.11%).
norm: The two human viewers shared three of seventeen distinct tags (17.65%). We
  used their overlap as a reference for how differently people can describe the
  same image. For the archive, we also asked whether each tag was supported by
  the scene and whether the list would help a visitor find an encounter between
  a human and an AI.
guardrails: We asked for exactly ten single-word tags and preserved each
  original list so readers can inspect the comparison. Before adding a suggested
  tag to the catalog, we would check it against the image and the film. For
  example, we would include “glass” as a visible detail and discuss “trapped” in
  the exhibit interpretation, where we can explain that reading.
verdict: Ready with guardrails
---
All three viewers used the words “robot” and “technology,” but only the two human viewers included “human.” That omission matters for our archive. Someone searching for robots could find this image through Gemini’s tags. Someone looking specifically for interactions between people and machines would have less to go on. The student’s word “glass” adds another detail that changes how we read the scene. Caleb and Ava can see and speak to each other, yet the partition makes clear who is being observed.

The human viewers also saw different things. The student wrote “glass,” while the friend wrote “reflection,” “tension,” and “trapped.” A reflection is something a viewer can point to in the image. Feeling trapped is one way to interpret Ava’s position. Even a small wording choice affected our scores: “lab” and “laboratory” counted as different tags, although both describe the same setting. The percentages tell us how often the lists used the same words. They cannot tell us which viewer understood the scene best.

We would use Gemini to suggest initial search terms. Before publishing this record, we would keep useful terms such as “robot” and “laboratory,” add “human” and “glass,” and leave out “cyborg,” since the film presents Ava as a robot. A curator’s review helps visitors find the image and understand why this particular encounter belongs in a collection about human–AI relationships.