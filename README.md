# Geometric Logic Fabric

[Lire en français](README.fr.md)

**Independent systems research by Jérémie Fréreault**

Can a computing system learn from experience, keep what it learns, and adapt when the world changes? I started Geometric Logic Fabric (GLF) to explore that question, beginning with a narrower one. Could organizing computation around spatial relationships pay off against well-optimized alternatives?

## Milestones

- **A prototype with reproducible behavior.** Two independent implementations agreed on the prototype’s behavior across the audited test suite, including when execution resumed from saved state. That gave the project a firm basis for comparing performance.
- **The first performance hypothesis failed.** GLF was slower than the best eligible alternative in all 125 configurations of a preregistered single-threaded CPU study. That result closed the first performance claim and shifted the research toward what the system could learn and retain.
- **A narrow learning result held up.** In a held-out experiment, a later prototype learned to associate delayed feedback with earlier actions. Conventional graph and queue baselines matched it exactly. That established the behavior and left the case for a geometric advantage open.
- **Two learners developed complementary roles.** In a simulated lifting task, neither learner started with an assigned role. With feedback tied to the shared lift, 15 of 16 pairs learned complementary roles, compared with 3 of 16 given independent feedback.
- **The environment became a shared memory.** In a separate simulation, one learner left a mark that another could read after the original cue was gone. Fourteen of 16 pairs learned a shared convention and used it to sort objects. No pair met the criterion in any of the three control conditions.
- **Two skills persisted after early support ended.** In a simulation, the system learned a pair of manipulation tasks and retained them through further practice. On a fresh test sequence, 58 of 80 cases met the two-skill criterion with early support, compared with 5 of 80 without it. The gains came with more simulated movement and were specific to the tasks studied.

## Where GLF fits

Amorphous computing showed how local interactions can produce coordinated behavior. GraphPulse showed what event-driven execution can do for graph processing. Work such as e-prop showed that recurrent spiking networks can learn online from delayed feedback. [Amorphous Computing](https://groups.csail.mit.edu/mac/projects/amorphous/papers/aim1665.pdf) · [GraphPulse](https://www.cs.ucr.edu/~gupta/research/Publications/Comp/graphpulse2020.pdf) · [e-prop](https://www.nature.com/articles/s41467-020-17236-y)

Coordination through changes to a shared environment has a history in distributed construction. GLF’s narrower experiment asked whether two learners could acquire a shared convention for a mark whose meaning mattered after the original cue was gone. [Coordination in Distributed Building](https://pubmed.ncbi.nlm.nih.gov/17758813/)

GLF asks whether organizing computation spatially buys anything once the total cost is counted, and whether learned behavior survives changes in the environment. The CPU comparison answered the first question for one prototype and workload family. The learning results show retention and cooperation in specific simulations. An advantage over conventional approaches and transfer to genuinely new tasks remain open.

## What’s next

The next experiment asks what happens when an opportunity to act expires on its own clock. A system may retain a skill and still respond too late to use it. I want to find out whether making one learned action faster consistently costs time on the other, and whether that trade-off survives a repeat test. The current evidence comes from software experiments. Hardware performance and energy use remain open questions.

## Research methodology

I want to move from short, individually tuned experiments toward a persistent simulated environment where a system can keep learning through interaction. Its actions should have consequences that matter later. Over time, it should be able to build on what it already knows with fewer externally directed corrections.

I’ll still use controlled experiments to find out what the system learned. For each new capability, I’ll define what success and failure would look like, compare against credible alternatives, and check whether the behavior persists after support is withdrawn. I’ll test transfer on unfamiliar tasks and report the cost alongside the result, including failures and ties.

## Long-term direction

The progression I want to explore starts with simple goals under resource constraints, then builds toward using new tools, keeping track of objects that are out of view, and communicating and cooperating with others. Play, music, and creative activities could eventually test whether skills carry over into open-ended settings.

Before introducing social interaction, I want to decide which experiences are appropriate, what safeguards and stopping rules should apply, and how differences between simulated and human time might affect communication. What responsibilities do we take on when people begin to treat a learning system as a social participant? I’ll study observable abilities such as taking turns, repairing misunderstandings, and recognizing boundaries. The research question is whether a system can learn to participate in human settings while developing along a path of its own.

_Research snapshot, December 2026._
