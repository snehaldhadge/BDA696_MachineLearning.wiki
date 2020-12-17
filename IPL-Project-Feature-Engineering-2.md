
## Feature Engineering

### Brute Force plot for feature Bowling Average and Bowling Strike Rate
<img src ="https://user-images.githubusercontent.com/6909574/102557200-79989880-407f-11eb-8cfc-c782b48012a2.png" height="500" width="500"/>

### Combining the weak and highly correlated feature to form new feature
> <table>
> <tr><th>Feature</th><th>Description</th></tr>
> <tr><td>Batting Index</td><td>BattingAverage * Batting Strike Rate</td></tr>
> <tr><td>Bowling Index</td><td>BowlingAverage * Bowling Strike Rate</td></tr>
> </table>
Removing other redundant features such was WickDown and WickTaken

1. Random Forest Feature Importance
<img src ="https://user-images.githubusercontent.com/6909574/102555990-badb7900-407c-11eb-8b57-da3384d94a22.png" height="500" width="500"/>

2. Difference with Mean of Response Weighted Top 5 features:

<table>
<tr><th>Feature</th></tr>
<tr><td>Batting Index</td><td><img src ="https://user-images.githubusercontent.com/6909574/102556115-fe35e780-407c-11eb-9352-2f83ac6e628c.png" height="500" width="500"/></td></tr>
<tr><td>Bowling Index</td><td><img src ="https://user-images.githubusercontent.com/6909574/102556204-376e5780-407d-11eb-8ad7-f5a4466e97a7.png" height="500" width="500"/></td></tr>
</table>





[Next Step: Fitting Model](https://github.com/snehaldhadge/BDA696_MachineLearning/wiki/IPL-Project-Model)