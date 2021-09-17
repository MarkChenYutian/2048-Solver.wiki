# Welcome to the 2048 Project Wiki!

Current Pages:

* 🚀 Create your own agent

# The 2048 Project

We try to use Artificial Intelligence, Machine Learning, and traditional algorithms to create a bot that out-performs human when playing 2048

# Benchmark

How to evaluate one game: *The sum of all numbers in the state when game is over*

Below data: Let each agent play 2,000 games and calculate the summary statistics from all scores.

|                         | Std.     | Med  | Mean     | Max  | Min  |
| ----------------------- | -------- | ---- | -------- | ---- | ---- |
| Greedy Agent            | 193.1929 | 526  | 549.5292 | 1254 | 122  |
| Genetic Algorithm Agent | 222.4283 | 538  | 564.619  | 1730 | 142  |
| Tree Evaluate Agent\*   | 337.8625 | 1016 | 1006.532 | 2096 | 212  |

\* Under sampling setting of `(True, 3)` and depth setting of `max(4, 7 - len(get_empty_tile(self.state)))`
