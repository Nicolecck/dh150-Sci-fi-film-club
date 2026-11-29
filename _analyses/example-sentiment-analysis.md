---
title: What do the tags leave out?
task_type: Classification / tagging
artifact: Screenshot from Caleb and Ava’s first meeting in Ex Machina (2014),
  showing them facing each other across a glass partition.
tool: Name of the tool and its version, for example VADER or a specific chatbot model
prompt_settings: We used the Ex Machina screenshot with the prompt “Provide
  exactly 10 single-word archival tags for this input.”
manual_approach: One student and a friend each described the same screenshot
  using ten single-word tags. We kept both lists so we could compare which
  details each person noticed and how their choices compared with Gemini’s.
manual_result: "Student tags: robot, human, technology, artificial,
  intelligence, laboratory, future, interaction, machine, glass. Friend’s tags:
  robot, stare, tension, human, lab, innovative, trapped, reflection,
  scientific, technology. The two people used three identical words: robot,
  human, and technology."
ai_result: The tool matched the reconciled human labels on 13 of 20 sentences
  (65 percent).
metric: Percent agreement with the reconciled human labels.
norm: Human-to-human agreement (85 percent here) is used as the ceiling. A tool
  close to that level would count as reliable for this task. Say where your norm
  comes from.
guardrails: |-
  - Asked the model to label each sentence separately instead of the whole text.
  - Required one of three allowed labels so answers could be counted.
  - Spot-checked every sentence it labeled negative.
verdict: Ready with guardrails
---
*This is a sample showing the shape of a good analysis. The numbers are invented. Replace everything.*

Write the qualitative half of the comparison here. Where did the tool and the humans disagree, and why? Did the tool miss irony, period language, or context that a reader would catch? Which errors would matter for an archive, such as a catalog record that confidently mislabels a source, and which would not? End by explaining your verdict: given what you saw, would you trust this tool in an archive, and under what conditions?