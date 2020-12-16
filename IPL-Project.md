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

Batting and Bowling Statistics were calculated for each match such as

<table>
    <tr><th>Features</th><th>Formula</th></tr>
    <tr><td>Batting StrikeRate(SR)</td><td>(Runs Scored by batsman) / Balls Faced </td></tr>
    <tr><td>Batting Average(BA)</td><td>(Runs Scored by batsman) / (Runs Scored by batsman) / Number of Wickets </td></tr>
    <tr><td>Run Rate</td><td>Runs (includes extras)/ Over </td></tr> 
    <tr><td>Bowling Average</td><td> Runs Conceded/ Wicket </td></tr> 
    <tr><td>Bowling Strike rate</td><td> Number of balls bowled per wicket taken </td></tr>
    <tr><td>Bowling Economy Rate</td><td>Runs/Overs bowled </td></tr> 
    <tr><td>Fifty</td><td>Runs made by batsman >=50 and <100</td></tr> 
    <tr><td>Extra_Runs</td><td>otal Extra_Runs </td></tr> 

</table>







