# 1. Overview
## Background
We disregard all past work in this area not out of a lack of respect, but out of cognition that much has changed as of late with regards to the capabilities afforded by large language models. As a result, wide ranges of technical problems are instantly vanished, leaving us with the renewed attention to dedicate to the remaining problems in building a Conversational Tutor, which we do in this design.

## Scope
We set scopes to protect ourselves from the pitfalls of boiling the ocean, as others before us have done. We do not linger on analyzing their successes - or myriad mistakes - but focus on our own action.

### Span of Knowledge
We do not propose to develop a universal Model of Knowledge, one which can be expanded to encompass anything and quite literally everything. We reject the Entity-Relationship model as too abstract though beneficial as a general purpose model, and we focus instead on modeling knowledge only insofar it is useful to the Learner, ergo useful to us.

### Range of Functionality
We do not propose to develop a universal knowledge repository, an aide to research on any topic, but specifically a Conversational Tutor that can operate on a set of manually created/curated Models of Knowledge to serve the Tutoring function, that is to say to understand the learner's knowledge, understand the Learner's confusion, and deliver through dialogue a reasonable, comprehensible and comprehensive, and friendly resolution to the Learner confusion, thus enabling the Learner to proceed towards mastery of a particular concept, topic, and subject.

### Mechanism of Learning
We do not propose to develop a dynamic, multimedia, multimodal vehicle of learning, but to limit ourselves to the most simple scope of learning through dialogue, not unlike in the Socratic method but obviously with simplifications for practical considerations. While multifarious means exist to enrich the learning environment for the Learner which may measurably improve learning outcomes, we ignore them all here to focus on the singular concentration that remains interesting.

### General Intelligence
We do not propose to develop any generalizable intelligence or anything intelligent of any sort. We propose in fact to do the opposite, which is to rely on manually curated, hard coded data files for information about the world. We propose to create software that serves a single purpose, which is to aid learners in their learning journey.

And yet, we should aim to develop something of value to learners and therefore to educators the world over.

> Therefore, let us be concrete in this abstraction, practical in our theorycraft, and finally useful in our purpose.

# 2. Problem Statement
We want to develop a Conversational Tutor which can:

* Diagnose the Learner's Model of Knowledge, identifying
  * What the Learner knows that is correct,
  * What the Learner knows that is incorrect, and
  * What the Learner does not know, and then
* Develop a conversation plan to address the Learner's knowledge gaps (missing) or points of confusion (erroneous).
* Deliver the conversation plan in a natural language conversational fashion and adapt dynamically to Learner feedback, to ensure that the Learner is enabled in achieving the desired Learning Outcomes.

## Model 
Model of Knowledge
### As exists in textbooks or language models
### As exists in learners' minds
### Knowledge Delta
2 types of issues: confusion | gap

## Metrics
Overall, we want to measure lowered Learner cognitive burden, efficient, precise, and tailored delivery of value, and dynamic resilience to handle many though likely not all Learner prompts and situations.

### Diagnosis 
1. Number of conversational turns required to arrive at a diagnosis.
2. Learner's subjective rating of self-perceived effort required to arrive at a diagnosis.
3. Accuracy of diagnosis of learner's model of knowledge (`nodes correctly diagnosed / total nodes`).
4. Precision of diagnosis of learner's model of knowledge (minimize distance from conceptual leaf node).
### Conversational Plan 
1. A. Effectiveness of conversational plan in addressing learner issues (`# issues remaining / # issues identified`).
1. B. Effectiveness of conversational plan in addressing learner issues (`# issues remaining / # issues reported`).
### Delivery 
1. Smoothness (minimize `# user interruptions`, `# user abandonments`).
2. Efficiency (minimize `time taken` to deliver, `# turns taken` to deliver).

# 3. Recommended Approach
We develop a tree-based framework of knowledge where knowledge trees may be created and curated by subject matter experts and navigated by an algorithm during Learner chat to construct Conversation Plans, which may be executed against a chat system and a large language model (LLM) which generates the natural language responses which may help a Learner fill in knowledge gaps and clear up any confusion.

## Flow
1. Quiz to Determine Learner State
2. Develop Conversation Plan Based on Learner State
3. Administer Tutoring Conversation
4. Dynamically Quiz Learner, Verify Understanding, Adapt

### System Overview
Cool diagram

## Model
### Knowledge Model
Tree Abstraction and Relevance Implementation details

### Knowledge Constructor
Manual MD DB

## Algorithms
### Conversation Planner
UCS or Factor Graph
Goal seeking

### Command Composer
Simple compose Grammar tree templates... overkill or necessary?

### Dialog Interaction (Chat)
Cmd line if PS not to horrible

## Conversation/Thought Navigator
### Intent Parsing
Assume education intent
Limit interaction to question-answer to begin with
Later on can map ConfusionIntent or similar to a word2vec-based or perhaps token-space distance graph.
Our formal task is not to actually carry out a fully fledged conversation, but rather
To complete the tutoring task in a conversational manner
One which maximizes the learning outcomes of a learner.

# 4. Alternate Approaches
## 1. Fine Tune a LLM
Even with rewards modeling, it implies a lot that you are somehow storing in the model. It just seems like a stretch that you can do that - implicitly dynamically modeling Learner state, as the Learner is learning, and then inferring across knowledge domain boundaries.

## 2. Hire a human tutor
$$$$
## 3. Leave the Learner in ignorance, wait for AGI
Efficient, but not human friendly

# 5. Launch Plan
## Launch
No plan. Publish to Github and let someone else take the baton.

## Operate
Hands off for the most part. Integrate with popular chat tools like Discord/Slack.

## Scale
Nice scaling, human built tailored trees, low skill can develop a lot of subjects.

