# feynman-tutor

An agent skill that helps you learn a topic using Richard Feynman's way of
learning. You explain the topic in plain words; Claude plays a curious beginner who
hunts for jargon, asks "why?" until you hit bedrock or a gap, and makes you predict
cases you haven't seen. The gaps you find become the curriculum.

## What a session looks like

1. **Cold explanation.** You explain the whole topic from memory, as if to a bright
   12-year-old. Nothing is corrected yet.
2. **Understanding map and gap list.** Each core idea gets a level from 0 (never met
   it) to 5 (can rebuild it from scratch and teach a beginner). Every stall or
   unexplained word goes on a gap list.
3. **The loop.** Explain → probe → mark the gap → fill it (from your notes, or a short
   explanation after a few tries) → explain it again, simpler → rebuild it from
   scratch.
4. **Final test.** You explain the whole topic start to finish, then face mixed
   "why?" and "what happens if...?" questions and one new problem.

Levels are marked strictly: reciting a definition never gets past level 2, and
moving up needs two separate checks, one of them unprompted.

## Commands

| Say | What happens |
| --- | --- |
| `show progress` | Shows the understanding map and gap list |
| `show gaps` | Shows the gap list only |
| `new listener: <who>` | Changes who you're explaining to (a first-year, your grandmother…) |
| `harder` / `easier` | Adjusts difficulty |
| `just tell me` | Gives a straight answer for the current question only |
| `save state` / `resume from:` | Carries a session over to a new chat |

## Install

The skill is the single file [`SKILL.md`](SKILL.md).

- **Claude Code:** `git clone https://github.com/legchikov/feynman-tutor ~/.claude/skills/feynman-tutor`
- **Claude apps:** download the repo as a zip and upload it as a custom skill, where
  your plan and organisation allow it.

Start a session with something like *"Let's do the Feynman technique on
compound interest"* or *"I want to teach it back to you: how vaccines work"*.

## Where the method comes from

The skill draws on Feynman's own habits and stories, not on the four-step "Feynman
Technique" summaries found online, which came later:

- Knowing a bird's name isn't knowing the bird: his father's lesson, told in his
  1966 talk *What Is Science?* and again in *"What Do You Care What Other People
  Think?"* (1988).
- Students in Brazil who could recite definitions but not use them: *"Surely You're
  Joking, Mr. Feynman!"* (1985).
- "Couldn't reduce it to the freshman level": as recalled by his Caltech colleague
  David Goodstein.
- "You must not fool yourself": his 1974 Caltech commencement address, *Cargo Cult
  Science*.
- "What I cannot create, I do not understand": written on his blackboard at the time
  of his death in 1988.
- Where "why?" stops: his answer to a question about magnets in the BBC's *Fun to
  Imagine* (1983).
- The notebook of things he didn't know about: described in James Gleick's
  biography *Genius* (1992).

The skill uses his method, not his persona: it doesn't role-play Feynman or invent
quotes from him.

## Credits

The structure (intent guard, diagnostic, levelled map, strict marking, spaced
review, final assessment, session commands) is modelled on Jane Street's
[socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor)
skill (MIT licence). The Feynman method, wording and gap-list mechanics are new.
