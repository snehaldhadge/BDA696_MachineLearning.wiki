
1. Random Forest Feature Importance
> <img src="https://user-images.githubusercontent.com/6909574/102415240-b051ae80-3fac-11eb-9b2f-a14dc4c8a176.png" height="400" width="500"/>

>    RandomForest Feature Importance indicates that Toss Winning is an important feature followed by Extras, Bowling Economy Rate, AverageRuns 
>    scored and WickDown

2. Difference with Mean of Response Weighted Top 5 features
> <table>
> <tr><th>Feature</th></tr>
> <tr><td>Net Run rate</td></tr>
> <tr><td>Bowling Economy</td></tr>
> <tr><td>Batting Strike Rate</td></tr>
> <tr><td>Batting Average</td></tr>
> <tr><td>Bowling Average</td></tr>
> </table>


3. Correlation
> <img src="https://user-images.githubusercontent.com/6909574/102415778-9e244000-3fad-11eb-9ee6-c40567589fba.png" height="400" width="500"/>`

>  From the correlation metrics we can see that there is a high correlation between BattingAverage and WicketsDown, BowlingAverage and `
>    BowlingStrikeRate, RunRate and BatStrikeRate, WicketsTaken and BowlingAverage and BowlingStrikeRate.`

>    BattingAverage is Runs Scored/NumberofWickets therefore there is a high correlation.`
>    BowlingAverage and BowlingStrikeRate though are bowling metrics but both are equally important.`


## Feature Engineering

Combining Batting Average and Batting Strike Rate to form new feature
> <table>
> <tr><th>Feature</th><th>Description</th></tr>
> <tr><td>Batting Index</td><td>BattingAverage * Batting Strike Rate</td></tr>
> <tr><td>Bowling Index</td><td>BowlingAverage * Bowling Strike Rate</td></tr>
> </table>
Removing other redundant features such was WickDown and WickTaken

1. Difference with Mean of Response Weighted Top 5 features:

<table>
<tr><th>Feature</th></tr>
<tr><td>Batting Index</td></tr>
<tr><td>Net Run rate</td></tr>
<tr><td>Bowling Index</td></tr>
<tr><td>Bowling Economy</td></tr>
<tr><td>Extras</td></tr>
</table>

2. 



[Next Step: Fitting Model](https://github.com/snehaldhadge/BDA696_MachineLearning/wiki/IPL-Project-Model)