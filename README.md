# Geometric Logic Fabric

[Lire en français](README.fr.md)

**Independent systems research by Jérémie Fréreault**

Can a computing system learn from experience, keep what it learns, and adapt when the world changes? I started Geometric Logic Fabric (GLF) to explore that question, beginning with a narrower one. Could organizing computation around spatial relationships pay off against well-optimized alternatives?

GLF explores a spatially organized, event-driven computing substrate made up of interconnected local processing sites. The project investigates how local learning, structural plasticity, and interactions between sites can produce lasting adaptive behavior.

## Milestones

### From a reproducible prototype to a learning system

- **A prototype with reproducible behavior.** Two independent implementations agreed on the prototype’s behavior across the audited test suite, including when execution resumed from saved state. That gave the project a firm basis for comparing performance.
- **The first performance hypothesis failed.** GLF was slower than the best eligible alternative in every configuration tested in a preregistered single-threaded CPU study. That result closed the first performance claim and shifted the research toward what the system could learn and retain.
- **A narrow learning result held up.** In a held-out experiment, a later prototype learned to associate delayed feedback with earlier actions. Conventional graph and queue baselines matched it exactly. That established the behavior and left the case for a geometric advantage open.

### Learning through interaction

- **A learner acquired the habit of looking before acting.** In a simulated food-finding task, it learned to check a visual cue when checking was cheap and to choose a tray directly when checking was costly. Every low-cost setting passed, compared with 25% in the original comparison.
- **A learned route transferred to an unfamiliar corridor.** Starting with no learned motor responses, the system acquired a route in a simulated room. After practice at two distances, it also solved a corridor length it had never encountered in every tested setting. The rules for interpreting the visual cue were supplied.
- **An acquired skill recovered after a change in motor wiring.** In a continuous simulation, the learner regained its reaching ability without a reset in every tested configuration under both wiring changes. The comparison that retained its old motor mappings recovered in none of those cases.
- **Assembly exposed a limit on generalization.** Every learner inserted the part in the wrong orientation on its first encounter with an unfamiliar part-and-socket combination. That included learners that had mastered every combination they had practiced.
- **Shorter communication routes came with higher assembly costs.** A simulated layout roughly halved traffic for one part of the computation in both sorting and assembly. Total traffic fell for sorting and rose by 28% for assembly. The two tasks made a case for counting the cost of the whole job.

### Learning with a partner

- **A strategy for finding help transferred to new layouts.** In simulation, the same search rule worked in every feasible held-out case. The fixed comparison missed every case that required looking beyond the initial options. Neither succeeded when a usable route was unavailable.
- **Some learners came to depend on one another.** In a simulated reaching experiment, 12.5% of jointly trained pairs retained a cooperative response and reached both targets together. In those pairs, both partners failed when tested alone.
- **The environment became a shared memory.** In a separate simulation, one learner left a mark that another could read after the original cue was gone. About 88% of pairs learned a shared convention and used it to sort objects. No pair in the control groups met the criterion.
- **Partners developed complementary roles.** In a simulated lifting task, neither learner started with an assigned role. In a follow-up that matched how often positive feedback occurred, About 94% of pairs learned a division of work when feedback depended on the shared lift, compared with 13% given independent feedback.
- **Cooperation transferred to unfamiliar partners.** In a separate test, previously successful learners practiced with a new cue about their partner’s action. They all went on to work with unfamiliar partners of both tested types and kept their ability to work with their original partners.

### Keeping skills over time

- **Rarely used skills survived a period of disuse.** In a simulated reaching task, the learner hit every target on the first return to movements it had stopped practicing. The comparison without protection for unused skills missed every target. A conventional representation reproduced the successful result.
- **Two skills persisted after early support ended.** In a simulation, the system learned a pair of manipulation tasks and retained them through further practice. On a fresh test sequence, about 73% of cases met the two-skill criterion with early support, compared with 6% without it. The gains came with more simulated movement and were specific to the tasks studied.

## Where GLF fits

Amorphous computing showed how local interactions can produce coordinated behavior. GraphPulse showed what event-driven execution can do for graph processing. Work such as e-prop showed that recurrent spiking networks can learn online from delayed feedback. [Amorphous Computing](https://groups.csail.mit.edu/mac/projects/amorphous/papers/aim1665.pdf) · [GraphPulse](https://www.cs.ucr.edu/~gupta/research/Publications/Comp/graphpulse2020.pdf) · [e-prop](https://www.nature.com/articles/s41467-020-17236-y)

Coordination through changes to a shared environment has a history in distributed construction. GLF’s narrower experiment asked whether two learners could acquire a shared convention for a mark whose meaning mattered after the original cue was gone. [Coordination in Distributed Building](https://pubmed.ncbi.nlm.nih.gov/17758813/)

GLF asks whether organizing computation spatially buys anything once the total cost is counted, and whether learned behavior survives changes in the environment. The CPU comparison answered the first question for one prototype and workload family. The learning results show retention, limited transfer, and cooperation in specific simulations. A general advantage over conventional approaches and transfer across different kinds of tasks remain open.

## What’s next

In the latest completed comparison, changing response speed changed elapsed time in every paired test while preserving what each learner acquired and retained. Those environments still waited for the learner to act. The next experiment asks what happens when an opportunity can expire independently, and whether speeding up one learned action repeatedly costs opportunities to use the other. Hardware performance and energy use remain open questions.

## Research methodology

I want to move from short, individually tuned experiments toward a persistent simulated environment where a system can keep learning through interaction. Its actions should have consequences that matter later. Over time, it should be able to build on what it already knows with fewer externally directed corrections.

I’ll still use controlled experiments to find out what the system learned. For each new capability, I’ll define what success and failure would look like, compare against credible alternatives, and check whether the behavior persists after support is withdrawn. I’ll test transfer on unfamiliar tasks and report the cost alongside the result, including failures and ties.

## Long-term direction

The progression I want to explore starts with simple goals under resource constraints, then builds toward using new tools, keeping track of objects that are out of view, and communicating and cooperating with others. Play, music, and creative activities could eventually test whether skills carry over into open-ended settings.

Before introducing social interaction, I want to decide which experiences are appropriate, what safeguards and stopping rules should apply, and how differences between simulated and human time might affect communication. What responsibilities do we take on when people begin to treat a learning system as a social participant? I’ll study observable abilities such as taking turns, repairing misunderstandings, and recognizing boundaries. The research question is whether a system can learn to participate in human settings while developing along a path of its own.

_Research snapshot, December 2026._
