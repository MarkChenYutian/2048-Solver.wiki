# Why follow this guide?

We use a standard benchmark script (`benchmark.py`) to collect data and compare all agents. Following this guide will help you create an agent that has all the required methods without difficulty. Also, inheriting from the abstract class `Agent` we pre-defined in emulator can encapsulate some less-relevant details of agent.

All you need to care is:

**Finding a function `f(state) -> 'optimal action in this state'`**

# Agent Abstract Class

The `Agent` abstract class is defined in `/emulator/agent.py`.

```python
class Agent(ABC):
    def __init__(self, initialState: Optional[List[List]]=None) -> None:
        """
        Initialize the agent. By default, only 'self.state' and 'self.stepCount' is initialized. You can also add
        whatever you want to run during initialization here.
        """

    def make_move(self, withGUI=True) -> None:
        """
        Will be called by benchmark main loop repeatedly. Get action from self.make_decision() and apply action to self.state
        """
    
    @abstractmethod
    def make_decision(self) -> str:
        """
        evaluate current status (`self.status`) and return an action ("up", "down", "left", "right")
        this method is called by make_move() function.
        """
    
    def clearState(self) -> None:
        """
        Re-initialize the agent. Called when running benchmark since we need to run 2,000 tests to get 
        the average performance of agent.
        """
```

`make_decision` method will get current state from `self.state` and return an optimized action at current time. The result of `make_decision` should be a string with value `up`, `down`, `left` and `right`.

# Register your agent in benchmark

In `benchmark.py`, there is dictionary called `agent_lib`. If you create your own agent, import them in the header of `benchmark.py`, then create a key-value pair of your agent. The key is the name of agent (a string) and the value is an agent object with proper initialization parameters.

For example, this is how three agents are registered in `benchmark.py`.

```python
agentLib = {
        "Greedy_Agent": GreedyAgent(),
        "GA_Agent": GeneticAlgorithmAgent(fromAgent=[], paramDict={
            "empty_tile_weight": 1.0388513188766846,
            "max_tile_weight": 1.217110527336104,
            "up_preference": 1.1857577900193952,
            "down_preference": 0.9060732062418375,
            "left_preference": 0.7893698799635284,
            "right_preference": 0.10917351624666222
        }),
        "Tree_Agent": TreeEvaluateAgent()
    }
```

# Example

```python
class ExampleAgent(Agent):
    def make_decision(self) -> str:
        if not check_state(self.state): raise GameOverException()
        return "up"
```