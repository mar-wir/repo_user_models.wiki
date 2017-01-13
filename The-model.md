## basic workings

The model uses gradient descent to attempt to maximize the players difficulty.
During base lining, we measure the mean and standard deviation. We set a threshold with a certain alpha.
If the alpha is 0.025, then it means that 2.5% of all frames contained a deviation above the threshold.
We can (more or less) now assume that the typical workload of the player is one, where pupil dilation occurs above the threshold 2.5 percent of the time.

So each level we set a fixed duration.
At the start of the level we set the gravity to nextgravity. and double a variable called nextgravity.
forEach time the player's dilation crosses the threshold, we subtract leveltime in seconds * fps * alpha * the current gravity.
If the player has crosses the threshold exactly the expected amount of times, then the gravity becomes constant. If the threshold is crossed more often, it drops, if it is crossed less often is raises.