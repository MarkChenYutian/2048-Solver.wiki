Unless necessary, we don't recommend to import third-part module (those packages not in generic Python 3) in the project.

Since there is only 16 cells in the 2048 game, it should be able to get good benchmark results without GPU acceleration etc. Therefore, try your best using pure Python.

If you do want to use them (for instance, use `PyTorch` to build a neural network to analyze the state), you should put your related code into a new file in `/emulator` and note the environment requirements at the beginning of file.