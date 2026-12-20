---
updated: 2026-12-04
aliases:
speaker(s): Ben Ye
concept(s):
  - misinformation
  - agent-based modelling
project(s):
---
* The online environment has spurred a dramatic growth in the dissemination and uptake of mis/disinformation and conspiracy beliefs
* Link between misbelief and commitment to ideologically-motivated extremism and real-world violence

### A-SIDE Paradigm
* Analyzing Social Interaction and Debate for Engagement and Extermism
* **Study 1:** Great Replacement -- Conspiracy around governments using immigration policy to majority-population
* **Study 2:** Sovereign citizens -- Dismissal of government order.

1. Take individual measures (profile measures: intuitive thinking, bullshit receptivity, schizotypy, dangerous world beliefs, collective autonomy restriction)
2. Experiment condition – random allocation to a group chat (manipulation) or individual exposition (control)
3. Measure outcomes after interaction -- conspiracy beliefs, social identification as a believer, conventional action intentions, radical action intentions

Latent Profile Analysis recovers three classes --> protected, vulnerable, threat-sensitive (Yip et al., in prep)
* This suggests that different interventions may need to be tailored to each class of individual
* Groups reduced conspiracy beliefs *Protected* participants; no effect for the other participants.
* The more the group endorsed conspiracy, the more participants were likely to endorse conspiracy (moreso for threat sensitivity and vulnerable)
	* Flow on effects to the opposition of immigration (study 1) and institutions (study 2)

Train LLM specific on chatroom data to profile --> use human codes and create an open-source intelligence to tag language and profile people.

### Agent-based modelling
* Treating belief as a distribution rather than a scalar.
* Each agent *i* has three states (*t* is a time-step in the conversation in the chatroom):
	* Prior belief – $B_i \sim Beta(\alpha_i, \beta_i)$ 
	* Opinion – $x_i(t) \in [0,1]$
	* Perceived group position - $Y_i(t)$ --> mixture of Beta distributions for in-group and out-group



--- 
#source/talk