The communication protocols work on the basis of a gradient protocol.

When the robots find themselves with at least one neighbour, they check if they have something behind them. If that is not the case, they assume an ID of 1 and starts broadcasting it via infrared communication. When a robot receives a value from one of its neighbours, there are two options:
1) it does not have an ID, therefore it increases the value by 1 and stores it as its own ID,
2) it has an ID, therefore it checks if the received value is +/- its own ID. If that is not the case, the robot initializes a recount of all IDs.

While a robot has an ID, it will keep broadcasting it for the other robots to check. These checks ensure that the robots can be freely reassembled by a user or autonomously.