Stage 1 of the project.

Thymios can be assigned letters by loading the corresponding file. Once a thymio has a letter, it will constantly check if it has neighbours. If that is the case, it will check how likely it is that this combination of letters will occur in an English word:
* If the likelihood is over 1/10, the robot is happy and will turn green. 
* If the likelihood is between 1/10 and 1/20, the robot signals that there might be something wrong by turning yellow.
* If the likelihood is lower than 1/20, the robot is unhappy and turns red.

There are three different files for each letter that can be used for spelling tasks:
1. No movement & no happiness reduction. Regardless of how happy the robot is, it will stay motionless where the user puts it until it is either shut down or moved
2. Movement & happiness reduction. Once the robot has determined its happiness with its current neighbours, it starts decreasing its happiness over time. Once a threshold is hit, it walks away to signal its unhappiness
3. All options. The user can change the behaviour of the robot within the files. Options include escape/no escape, how fast happiness is reduced, the escape speed and if the robot should display hints upon buttons being pressed

While different types can be used together, it is advisable to stick to one behaviour type for all robots within one run.