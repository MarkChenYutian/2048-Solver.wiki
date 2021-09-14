# Agent Abstract Method

There is an abstract class `Agent` in emulator. When you want to create an new agent, you need to inherit from this abstract class and implement the `make_decision(self)` method.

`make_decision` method will get current state from `self.state` and return an optimized action at current time. The result of `make_decision` should be a string with value `up`, `down`, `left` and `right`.

# Example

```python
class ExampleAgent(Agent):

    def make_decision(self) -> str:
        if not check_state(self.state): raise GameOverException()
        return "up"
```