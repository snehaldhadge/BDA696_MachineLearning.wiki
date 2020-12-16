# IPL Match Prediction
## Introduction to IPL
The Indian Premier League (IPL) is a professional Twenty20 cricket league in India usually contested between March and May of every year by eight teams representing eight different cities or states in India. [Source:Wiki](https://en.wikipedia.org/wiki/Indian_Premier_League)

<img src="https://user-images.githubusercontent.com/6909574/102299143-4f23cf80-3f07-11eb-91cd-0ef2c4496697.png" height="400" width="500"/>

Each team plays each other twice in a home-and-away round-robin format in the league phase.

## About the Data

The dataset is from Kaggle (https://www.kaggle.com/nowke9/ipldata). The data is for All Indian Premier League Cricket matches between 2008 and 2019.This is the ball by ball data of all the IPL cricket matches till season 11. 
The dataset contains 2 files: deliveries.csv and matches.csv.

matches.csv contains details related to the match such as location, contesting teams, umpires, results, etc.

deliveries.csv is the ball-by-ball data of all the IPL matches including data of the batting team, batsman, bowler, non-striker, runs scored, etc.

## Feature Engineering
Deliveries contain ball-by-ball data for all the IPL matches. First step was to aggregate the data to get match level statistics per inning like Total Runs, Total balls, Overs, Total No balls, Total Number of Fours Hit, Total Number of Sixes Hit, Total Dot Balls.

Batting and Bowling Statistics were calculated for each match per inning such as

<table>
    <tr><th>Features</th><th>Formula</th><th></tr>
    <tr><td>Batting StrikeRate(SR)</td><td>(Runs Scored by batsman) / Balls Faced </td><td>A high batting strike rate indicates a more aggressive batting.</td></tr>
    <tr><td>Batting Average(BA)</td><td>(Runs Scored by batsman) / Number of Wickets </td><td>Batting Average reflects higher quality of batting.
</td></tr>
    <tr><td>Run Rate</td><td>Runs (includes extras)/ Over </td><td>Run Rate for batting team must be high </td></tr> 
    <tr><td>Bowling Average</td><td> Runs Conceded/ Wicket </td><td>Displays good performance of Bowlers</td></tr> 
    <tr><td>Bowling Strike rate</td><td> Number of balls bowled per wicket taken </td><td>Lower the Strike Rate more effective is the bowling performance</td></tr>
    <tr><td>Bowling Economy Rate</td><td>Runs/Overs bowled </td><td>Display good bowling and Fielding performance</td></tr> 
    <tr><td>Century</td><td>Runs made by batsman >=100</td><td>Indicates how many batsman are in good form in team</td></tr> 
    <tr><td>Fifty</td><td>Runs made by batsman >=50 and <100</td><td>Indicates how many batsman are in good form in team</td></tr> 
    <tr><td>Extra_Runs</td><td>Total Extra_Runs </td><td>Total Extra Runs for the match</tr> 

</table>









