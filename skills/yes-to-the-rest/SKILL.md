---
name: yes-to-the-rest
description: Approve the recommendation on every question from the agent's latest round that this message doesn't answer. One round only; the session's answering protocol is unchanged afterward.
disable-model-invocation: true
---

Settle the open **round** in one move. The round is the set of questions your
most recent turn asked the user: numbered questions, an `AskUserQuestion` call,
or a closing question. Only that turn counts; questions from earlier turns keep
whatever state they had.

1. **Find the round.** If your most recent turn asked no questions, say
   `Nothing to approve: my last turn asked no questions.`, respond to the rest
   of the message, and end the skill here.

2. **Apply the user's answers.** The message that invoked this skill, its
   arguments included, may answer some questions in the round. A question is
   answered when the message points at it clearly: by its number, its title, or
   content that can only mean that question. A question the user only asks
   about ("what do you mean by X in Q3?") stays open: answer what they asked,
   then ask the question again with the clarification included.

3. **Approve the rest.** Every other question in the round is settled at the
   recommendation you gave for it, exactly that option and nothing wider. A
   question you gave no recommendation for stays open: ask it again, this time
   with a recommendation. Done when every question in the round is answered,
   approved, or open with a reason.

4. **Echo each approval** before moving on, one line each:
   `✅ Q<n> — <the recommended decision>`. Compress it to the decision itself:
   no restated question, no reasoning. Echo only approvals, not questions the
   user answered.

5. **Carry on** as though the user had answered every settled question: fold
   the answers in and take the step the round was blocking. If any question
   stayed open, ask only those, as a new round.

Approvals are stated by the user, not assumed: if the session writes them to
`GLOSSARY.md`, ADRs, or a spec, record them as the user's decisions.

This skill settles one round. For every round after it to default to your
recommendations, the user runs `silent-consent` instead.
