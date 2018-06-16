Many spatio-temporal trajectories are recorded without stop/move information and due to error and GPS noisiness it is difficult to infer which entries are stops and which are moves. However, this stop/move information is highly useful in semantic trajectory data mining scenarios where the user may wish to infer the places visited by a tracked entity. Yet, if stops cannot be determined neither can place visitation.

Fortunately, TrajSuite supports several stop/move detection algorithms for spatio-temporal trajectories. A modified [SMoT](http://www.inf.ufsc.br/~vania.bogorny/artigos/acmgis2007.pdf) (called GB-SMoT), [CB-SMoT](http://ieeexplore.ieee.org/document/5288000/?reload=true) (clustering-based), and [POSMIT](https://link.springer.com/article/10.1007/s10618-018-0568-8) (probability-based).

An illustratation of POSMIT result in TrajSuite is shown below:

![posmit in trajsuite](https://i.imgur.com/kxwILEg.jpg)

This can be found by going Pre-processing >> Find Stops/Moves >> POSMIT
