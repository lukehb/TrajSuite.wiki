TrajSuite supports mining regions of interest (RoIs) from trajectories. The approaches implemented are those from this [white paper](https://researchonline.jcu.edu.au/30096/).

Essentially all selected trajectories have a grid overlaid on them. Each grid cell is incremented for each unique trajectory that visits it. Then, the RoI algorithms expand dense grid cells and find so-called regions of interest.

Given that each RoI has a unique id, TrajSuite can then transform the selected trajectories into a series of RoI visitation sequences, which can be mined by traditional sequential pattern mining algorithms. TrajSuite supports a number of contiguous sequential pattern mining algorithms, mostly based on the following [white paper.](https://www.sciencedirect.com/science/article/pii/S0950705115002324)

A result of RoI/sequential pattern mining from TrajSuite is shown below:

![region of interest mining in trajsuite](https://i.imgur.com/RX1kcmJ.jpg)

This can be found by going RoIs >> Mine RoIs