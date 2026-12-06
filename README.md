# Geometric Logic Fabric

**Independent systems research by Jérémie Fréreault**

Can a computing system learn from experience, keep what it learns, and adapt when the world changes? I started Geometric Logic Fabric (GLF) to explore that question, beginning with a narrower one. Could organizing computation around spatial relationships pay off against well-optimized alternatives?

## Milestones

- **A prototype with reproducible behavior.** Two independent implementations agreed on the prototype’s behavior across the audited test suite, including when execution resumed from saved state. That gave the project a firm basis for comparing performance.
- **The first performance hypothesis failed.** GLF was slower than the best eligible alternative in all 125 configurations of a preregistered single-threaded CPU study. That result closed the first performance claim and shifted the research toward what the system could learn and retain.
- **A narrow learning result held up.** In a held-out experiment, a later prototype learned to associate delayed feedback with earlier actions. Conventional graph and queue baselines matched it exactly. That established the behavior and left the case for a geometric advantage open.
- **Two skills persisted after early support ended.** In a simulation, the system learned a pair of manipulation tasks and retained them through further practice. On a fresh test sequence, 58 of 80 cases met the two-skill criterion with early support, compared with 5 of 80 without it. The gains came with more simulated movement and were specific to the tasks studied.

## Where GLF fits

Amorphous computing showed how local interactions can produce coordinated behavior. GraphPulse showed what event-driven execution can do for graph processing. Work such as e-prop showed that recurrent spiking networks can learn online from delayed feedback. [Amorphous Computing](https://groups.csail.mit.edu/mac/projects/amorphous/papers/aim1665.pdf) · [GraphPulse](https://www.cs.ucr.edu/~gupta/research/Publications/Comp/graphpulse2020.pdf) · [e-prop](https://www.nature.com/articles/s41467-020-17236-y)

GLF asks whether organizing computation spatially buys anything once the total cost is counted, and whether learned behavior survives changes in the environment. The CPU comparison answered the first question for one prototype and workload family. The learning results show retention in a pair of simulated tasks. An advantage over conventional approaches and transfer to genuinely new tasks remain open.

## What’s next

The next experiment asks what happens when an opportunity to act expires on its own clock. A system may retain a skill and still respond too late to use it. I want to find out whether making one learned action faster consistently costs time on the other, and whether that trade-off survives a repeat test. The current evidence comes from software experiments. Hardware performance and energy use remain open questions.

_Research snapshot, December 2026._
