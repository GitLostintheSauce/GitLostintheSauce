Physics undergrad at Lehigh, working with Columbia's Plasma Physics Lab. I build systems that
infer things which can't be measured directly, then spend most of my time trying to break my
own results.

- **[CUTE_TEST_Fusion](https://github.com/GitLostintheSauce/CUTE_TEST_Fusion)** reconstructs
  plasma state from 130 magnetic sensors, with a from-scratch surrogate that does it in
  microseconds. Checking the ensemble error bars showed they were overconfident, so I fitted
  a rescaling and now report the calibrated ones.
- **[arc-advanced-divertors](https://github.com/GitLostintheSauce/arc-advanced-divertors)** asks
  how hard it is to form and hold advanced divertor configurations (X-point target, super-X,
  X-divertor, snowflake) on ARC V3A with its real coils, shielding and pulse, using TokaMaker
  and coupled TokaMaker+TORAX runs. Each study ships with its own report, and CI reruns the
  baselines and checks them against committed results.
- **[LLM-Learning-to-Larp](https://github.com/GitLostintheSauce/LLM-Learning-to-Larp)** is me
  teaching myself LLM and agent internals by building an agent by hand, then swapping the
  model out from under it. Rule for the whole repo: I only keep a sentence if I can defend
  it aloud with nothing open.
- **[Quantum-Prisoner-s-Dilemma-Simulation](https://github.com/GitLostintheSauce/Quantum-Prisoner-s-Dilemma-Simulation)**
  asks when entanglement makes cooperation rational, and what that does to economic
  equilibria. Two independent implementations, cross-checked against a NumPy reference.
- **[kalshi-signal-toolkit](https://github.com/GitLostintheSauce/kalshi-signal-toolkit)** tests
  whether prediction markets are calibrated. Fee- and spread-aware, and built so that finding
  no edge is a valid answer.
