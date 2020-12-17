
1. Random Forest Feature Importance
> <img src="https://user-images.githubusercontent.com/6909574/102415240-b051ae80-3fac-11eb-9b2f-a14dc4c8a176.png" height="400" width="500"/>

>    RandomForest Feature Importance indicates that Toss Winning is an important feature followed by Extras, Bowling Economy Rate, AverageRuns 
>    scored and WickDown

2. Difference with Mean of Response Weighted some features 
> <table>
> <tr><th>Good Feature</th></tr>
> <tr><td>Fours</td><td><img src ="https://user-images.githubusercontent.com/6909574/102554264-49e69200-4079-11eb-84bf-18b2b23c8710.png" height="400" width="400"/></td></tr>
> <tr><td>Fifties</td><td><img src ="https://user-images.githubusercontent.com/6909574/102554162-13107c00-4079-11eb-95ac-79829ecc8a7d.png" height="400" width="400"/></td></tr>
> </table>

Weak Predictors were
> <table>
> <tr><th>Weak Feature</th></tr>
> <tr><td>WickTaken</td><td><img src ="https://user-images.githubusercontent.com/6909574/102555096-ecebdb80-407a-11eb-9bb8-74f8b0bfe2a4.png" height="400" width="400"/></td></tr>
> <tr><td>Bowling Strike Rate</td><td><img src ="https://user-images.githubusercontent.com/6909574/102554545-e741c600-4079-11eb-8164-84ed4a7dc5ec.png" height="400" width="400" /></td></tr>
> </table>


3. Correlation
> <img src="https://user-images.githubusercontent.com/6909574/102415778-9e244000-3fad-11eb-9ee6-c40567589fba.png" height="400" width="500"/>`

>  From the correlation metrics we can see that there is a high correlation between BattingAverage and WicketsDown, BowlingAverage and `
>    BowlingStrikeRate, RunRate and BatStrikeRate, WicketsTaken and BowlingAverage and BowlingStrikeRate.`

>    BattingAverage is Runs Scored/NumberofWickets therefore there is a high correlation.`
>    BowlingAverage and BowlingStrikeRate though are bowling metrics but both are equally important.`


## Feature Engineering

Combining the weak and highly correlated feature to form new feature
> <table>
> <tr><th>Feature</th><th>Description</th></tr>
> <tr><td>Batting Index</td><td>BattingAverage * Batting Strike Rate</td></tr>
> <tr><td>Bowling Index</td><td>BowlingAverage * Bowling Strike Rate</td></tr>
> </table>
Removing other redundant features such was WickDown and WickTaken

