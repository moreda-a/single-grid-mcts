# Monte Carlo tree search on a single grid

[Java driver](fast-mapf/src/main/PrimaMain.java) · [Inputs](fast-mapf/input/testcase/) · [22-instance benchmark](https://github.com/moreda-a/cooperative-task-assignment) · [Pathfinding projects](https://github.com/moreda-a/multi-agent-pathfinding#related-repositories)

This version runs a single grid with a choice of six scoring models. Use it to trace how the planner selects moves and updates agent positions. For a batch of named paper instances, use [the cooperative task assignment benchmark](https://github.com/moreda-a/cooperative-task-assignment#instance-index).

## Run the default example

From the repository root, use a JDK in a POSIX shell.

```bash
cd fast-mapf
mkdir -p out
javac -encoding UTF-8 -d out src/*/*.java
java -cp out main.PrimaMain
```

The [configuration](fast-mapf/input/configuration.txt) selects `PRIMA` and [testcase-14.txt](fast-mapf/input/testcase/prima/testcase-14.txt). The row of six booleans selects the reward models. To run only the first, change that row to `true false false false false false`.

## Two planning problems

- **Task assignment.** Each agent plans its next move, and the simulation combines the moves before the next round. See the [PRIMA state](fast-mapf/src/prima/PRIMA_State.java) and the [search loop](fast-mapf/src/main/MonteCarloTreeSearch.java). Related work includes our [ICCAR 2020 paper](https://doi.org/10.1109/ICCAR49639.2020.9108073) and its [extended preprint](https://arxiv.org/abs/1910.12062).
- **Numberlink.** The [COG implementation](fast-mapf/src/cog/) connects matching labels with disjoint paths. Our [CoG 2019 paper](https://ieee-cog.org/2019/papers/paper_254.pdf) describes the problem, and our [FICC 2022 study](https://oulurepo.oulu.fi/handle/10024/34032) compares approaches.

The driver reads paths relative to the inner `fast-mapf` directory. To run a different task-assignment case, change the filename under `PRIMA` to another file in [the same directory](fast-mapf/input/testcase/prima/).
