# Auto research

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Agents that run many world-model or JEPA training experiments and keep what improves real planning.

## Has anyone done it?
Nearly. The status holds, since Autoscience sells agents that improve a customer's own model and nobody was found selling this for world models, but the idea is further along than the first answer said: a 2026 paper already has an agent change nine world models, including V-JEPA 2 and DINO-WM, and keep only changes that pass a fixed test, and a robotics company has used an agent to tune its own world-action model.

## What is still missing
A cheap score shown to match real robot success, used by the agent itself to decide what to keep. VERDI checked the real robot only afterwards, with 20 attempts per task and wide error ranges. No one was found selling this for world models, and no customer was found asking for it.

## The simplest thing people would do instead
Point a general coding agent, or Autoscience's Mira, at the team's own training code and use simulator task success as the score.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
