# Where these rules come from

Researchers have spent a lot of time asking what conscientious people do, how systems fail, and who gets left doing the cleanup. [AGENTS.md](AGENTS.md) takes what you can use from that work and turns it into things you can actually ask an agent to do and check afterward. These sources explain why the kit asks for certain things. They don't establish that the kit works better on your project.

## Conscientiousness and engineering

- Brent W. Roberts, Oleksandr S. Chernyshenko, Stephen Stark, and Lewis R. Goldberg, [“The Structure of Conscientiousness: An Empirical Investigation Based on Seven Major Personality Questionnaires”](https://doi.org/10.1111/j.1744-6570.2005.00301.x) (2005). Start with the abstract for the distinction between the broad trait and its different parts.
- Michael S. Pritchard, [“Responsible Engineering: The Importance of Character and Imagination”](https://pubmed.ncbi.nlm.nih.gov/11506425/) (2001). Read this for the responsibilities of an engineer, beyond following a rule or avoiding a violation.

## Care and maintenance

- Joan C. Tronto, [*Moral Boundaries: A Political Argument for an Ethic of Care*](https://doi.org/10.4324/9781003070672) (1993), [“An Ethic of Care”](https://doi.org/10.4324/9781003070672-8). Read this when you're asking who notices a need, who takes responsibility, and who has to do the work.
- Steven J. Jackson, [“Rethinking Repair”](https://doi.org/10.7551/mitpress/9780262525374.003.0011), in *Media Technologies* (2014), ch. 11. Start here when the design looks good on paper but leaves somebody else keeping it usable.

## How systems fail

- Karl E. Weick and Kathleen M. Sutcliffe, [*Managing the Unexpected: Sustained Performance in a Complex World*](https://doi.org/10.1002/9781119175834) (3rd ed., 2015), [ch. 1, “Mismanaging the Unexpected”](https://doi.org/10.1002/9781119175834.ch01). Read it for why weak signs of trouble are worth following up.
- Nancy G. Leveson, [*Engineering a Safer World: Systems Thinking Applied to Safety*](https://doi.org/10.7551/mitpress/8179.001.0001) (2012), §4.1, “Safety Constraints,” p. 76. Start here to think about what has to stay true to prevent a loss.
- Richard I. Cook, [“How Complex Systems Fail”](https://how.complexsystems.fail/), [point 3](https://how.complexsystems.fail/#3), [point 5](https://how.complexsystems.fail/#5), and [point 7](https://how.complexsystems.fail/#7). Read these for how failures combine, why near misses matter, and why one root cause can be a misleading explanation.
- Algirdas Avižienis, Jean-Claude Laprie, Brian Randell, and Carl Landwehr, [“Basic Concepts and Taxonomy of Dependable and Secure Computing”](https://doi.org/10.1109/TDSC.2004.2) (2004), §2, “The Basic Concepts” ([author-hosted copy](https://www.landwehr.org/2004-aviz-laprie-randell.pdf)). Read it for a vocabulary to describe what failed and what other parts of the system depended on it.

If getting a claim wrong would hurt, put the claim, what supports it, and what you still can't prove in one short record.

## Feedback and adaptation

- Donella H. Meadows, [*Thinking in Systems: A Primer*](https://www.chelseagreen.com/product/thinking-in-systems/) (2008). Read this for how feedback and delays can make a reasonable-looking change behave differently over time.
- C. S. Holling, ed., [*Adaptive Environmental Assessment and Management*](https://library.sprep.org/content/adaptive-environmental-assessment-and-management-edited-cs-holling) (1978). The setting is environmental management; the idea the kit borrows is to learn from an intervention and use the result to decide what to do next.

## Who gets to decide

- Jack Stilgoe, Richard Owen, and Phil Macnaghten, [“Developing a Framework for Responsible Innovation”](https://doi.org/10.1016/j.respol.2013.05.008) (2013). Look for the discussion of anticipation, reflexivity, inclusion, and responsiveness.
- Filippo Santoni de Sio and Jeroen van den Hoven, [“Meaningful Human Control over Autonomous Systems: A Philosophical Account”](https://doi.org/10.3389/frobt.2018.00015) (2018). See “Meaningful Human Control: Tracking and Tracing Conditions.” Tracking includes relevant human reasons and facts about the environment. Tracing asks whether the outcome can be traced to people in the design or operation chain who understand the system and their responsibility. A final approval alone doesn't establish either.
- Lisanne Bainbridge, [“Ironies of Automation”](https://doi.org/10.1016/0005-1098%2883%2990046-8) (1983), and Madeleine Clare Elish, [“Moral Crumple Zones: Cautionary Tales in Human-Robot Interaction”](https://doi.org/10.17351/ESTS2019.260) (2019). Read these when you're asking whether the person left with responsibility also has a real chance to intervene.

## Leave something the next person can use

- Michael Nygard, [“Documenting Architecture Decisions”](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011). Start here when a consequential decision needs a short record of why it was made.
- Google, [“What to look for in a code review,” “Comments”](https://google.github.io/eng-practices/review/reviewer/looking-for.html#comments), and [*The Site Reliability Workbook*, “Postmortem Culture: Learning from Failure”](https://sre.google/workbook/postmortem-culture/). Use the first to decide what reasoning belongs next to the code and the second to decide what to leave behind after a failure.

## How much to put in agent instructions

- Jai Lal Lulla et al., [“On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents”](https://arxiv.org/abs/2601.20404v2) (2026, arXiv v2).
- Thibaud Gloaguen et al., [“Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?”](https://arxiv.org/abs/2602.11988v3) (2026, arXiv v3).

Lulla et al. (§4, Table 1) compared Codex runs with and without an existing root file. Median runtime and output tokens fell; total token usage did not show a statistically significant difference. Their manual check was not a full correctness evaluation. Gloaguen et al. (§§4.1–4.2 and Appendix B, Fig. 13) compared generated or developer-written files with no file in different benchmark settings. Generated files raised average inference cost without a statistically significant improvement in task resolution in the main comparison. They found no clear relationship between file length and success or cost. Neither study establishes an ideal file length. Keeping these instructions short enough to use on every job is a choice this kit makes.

## When adding a source

Give the author, a linked title, and the year or version when known. If you're relying on a specific passage, give the printed page, section, or heading that gets a reader there. Prefer a DOI or the author's or publisher's copy. Link to PDFs rather than adding them to the kit. For a claim tied to a particular project revision, link to the commit and file, with a line range if useful. For a test result, name the build or artifact you actually tested and point to the evidence.
