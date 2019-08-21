The communication protocols work on the basis of a gradient protocol.

When the robots find themselves with at least one neighbour, they check if they have something behind them. If that is not the case, they assume an ID of 1 and starts broadcasting it via infrared communication. When a robot receives a value from one of its neighbours, there are two options:
1) it does not have an ID, therefore it increases the value by 1 and stores it as its own ID,
2) it has an ID, therefore it checks if the received value is +/- its own ID. If that is not the case, the robot initializes a recount of all IDs.

While a robot has an ID, it will keep broadcasting it for the other robots to check. These checks ensure that the robots can be freely reassembled by a user or autonomously.

There are two types of defensive checks being used:
1) average of the last 10 sensor reading needs to be between -10 and 10. This allows a more stable check for zero values, however it takes up a substantial part of the bytecode allowance. This is used for version 1-3 for the letters
2) the current sensor reading only needs to be between -10 and 10 to be considered as zero. This is more prone to erronous readings but it takes up less of the bytecode allowance. Therefore, it is used for version 4 of the letters, simple grammar and the autonomous assembly.