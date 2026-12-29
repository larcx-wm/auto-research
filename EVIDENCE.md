# What was found: Auto research

From the sweep on 28 December 2026. AI agents did the searching, and nobody was interviewed. Check a source before you quote it.

**Score:** 2 out of 5. **Has anyone done it?** Nearly.

## Signs anyone wants it
There is evidence that the usual score misleads, but none of anyone asking to buy this. One paper found almost no link (r = -0.010) between one-step prediction error and planning success across later training checkpoints: https://arxiv.org/abs/2610.19375. An independent rerun of LeWorldModel also found that prediction accuracy did not predict long-range planning success: https://arxiv.org/abs/2608.10145. Another paper offers a better way to judge models for planning: https://arxiv.org/abs/2611.28919.

## Who might pay
Possibly small robotics or driving teams that train their own world model and lack research staff. No named buyer was found, and the teams most able to use it can build it themselves.

## What the second check changed
The first answer said no public study has agents change a world model and check that robot behaviour gets better. That is no longer accurate. VERDI (arXiv 2608.09537) does most of it: a language-model agent proposes and writes changes, and a fixed checker the agent cannot alter accepts or rejects them. For the Cosmos 3 world-action model the checks include simulated task success (drawer opening rose from 41% to 59%). The result was then tried on a real robot arm, where success rose from 18 of 40 to 25 of 40 attempts over two tasks. GigaAI also reports using an agent loop on its own world-action model, though it only tuned settings and judged them by action prediction error, not robot success. Promise stays at 2 and does not rise: in the VERDI paper, ordinary Codex and Claude Code reached about the same final quality, just with more tries, so the simple alternative is close behind. It is not 1 because no seller was found and a cheap score that reliably predicts real robot success is still missing.

## Closest matches
- [VERDI](https://arxiv.org/abs/2608.09537) (paper, same): An agent running on GPT-5.5 proposes and builds changes to pretrained world models, a fixed checker keeps only those that pass, and lessons carry over to the next model; tested on nine models including Cosmos 3, DreamerV3, DINO-WM and V-JEPA 2, with a small real-robot check done afterwards, not used to pick changes.
- [GigaWorld-Policy-0.5 (GigaAI and Tsinghua University)](https://arxiv.org/abs/2607.13960) (in house, near): GigaAI used an agent loop to launch short training runs of its own world-action model, compare them and extend the best ones; it searched settings such as learning rate and judged them by action prediction error on held-out data.
- [Talos](https://github.com/MiaoDX/talos) (open source, near): Free add-on skills that make Claude Code or Codex try a change, score it against a fixed test and undo it if it is not better, aimed first at driving and robotics; very small (3 stars), and its own status page says the real driving or robot test still has to be built.
- [dreamworld](https://github.com/ehsaaniqbal/dreamworld) (open source, near): A hobby project for letting agents run world-model experiments on a car-racing game, including planning and looking at failures; no results are shown in its readme.
- [RapidFire AI](https://rapidfire.ai) (company, loose): Sells software that runs many versions at once and stops weak ones early, but its home page is about language-model agents and fine-tuning, with no world models or robots mentioned.
- [Recursive](https://www.recursive.com) (company, loose): Building a system that automates AI research from idea to test, applied first to AI training itself; the home page offers no service for improving a customer's world model.
- [AutoWorldModel-Bench](https://arxiv.org/abs/2608.11216) (paper, near): Gives coding agents (Codex and Claude) six hours to improve a small world model of a simple video game; they improved it in 63 of 64 sessions and usually beat automatic settings search, but the score is prediction accuracy, and the authors deliberately leave planners and robot control out.
- [Autoscience (Mira)](https://www.autoscience.ai/mira) (company, near): Sells an agent that runs machine-learning experiments on a customer's own model and sends back code changes that beat the customer's own tests; the page mentions no world models or robots, but nothing on it rules them out.
- [NVIDIA TAO agent skills for Cosmos 3](https://developer.nvidia.com/blog/post-train-nvidia-cosmos-3-in-one-day-using-agent-skills/) (company, near): Lets a coding agent fine-tune the Cosmos 3 Nano world model and run a 43-trial settings search from a few prompts; it tunes only the part that answers questions about video, not the part that predicts video and actions, and is scored on question accuracy.
- [TIER IV Co-MLOps with AI agents](https://www.automotiveworld.com/news/tier-iv-turns-to-ai-agents-to-build-autonomous-driving-ai/) (company, near): Offers carmakers and suppliers agents that pick training data, fine-tune Cosmos to make synthetic driving scenes, and test driving models on car chips, with engineers approving the final decisions; no carmaker using it has been named.
- [ENPIRE (authors include NVIDIA and UC Berkeley researchers)](https://arxiv.org/abs/2606.19980) (paper, near): Lets coding agents reset a real robot scene, run a robot control model, check the result and rewrite the training code, reaching 99% success on some hand tasks; it improves robot control models, not world models.
- [autoresearch-robotics](https://github.com/jellyheadandrew/autoresearch-robotics) (open source, loose): A small hobby project (20 stars) that adapts Karpathy's overnight experiment loop to simulated robot arms and keeps changes by task success rate; no world model is involved.

## Turned out not to match
- AutoWorldModel-Bench: a real and close paper, but described wrongly; it covers eight games, not one simple video game, and gives the models exact game data, not images.
- NVIDIA TAO agent skills for Cosmos 3: the page is about tuning the part that answers questions about video, so it is not evidence of agents improving a model that predicts what happens next.

## World model companies whose pages mention it
- [GigaAI](https://arxiv.org/abs/2607.13960) (does it in house): It used an agent-based pipeline to propose training settings for its world-action model, run short trials, keep the best and train longer; this covered settings such as learning rate, judged on held-out action error.

## LLM companies it came from
Aster, Vertical, Recursive (Recursive Superintelligence), RapidFire AI, Poolside, Autoresearch, Inc. (launched as hiloop), Autoscience Institute, Autoscience
