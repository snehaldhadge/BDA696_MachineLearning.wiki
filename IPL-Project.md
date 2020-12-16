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

## Feature Creation
Deliveries contain ball-by-ball data for all the IPL matches. First step was to aggregate the data to get match level statistics per inning such as:
<table>
    <tr><th>Features</th><th>Description</th><th></tr>
    <tr><td>Total Runs</td><td>Runs Scored by the Batting Team</td></tr>
    <tr><td>Over</td><td>How many Overs did the match last</td></tr>
    <tr><td>Total No balls</td><td>Total No balls bowled</td></tr>
    <tr><td>Total Wide balls</td><td>Total Wide balls bowled</td></tr>
    <tr><td>Total Fours Hit</td><td>Total number of Fours hit by the batting team</td></tr>
    <tr><td>Total Sixes Hit </td><td>Total number of Sixes hit by the batting team</td></tr>
    <tr><td>Total Dot balls </td><td>Total Dot balls where no run were scored</td></tr>
    <tr><td>Total Leg Bye Runs </td><td>Total Leg Bye Runs</td></tr>
    <tr><td>Total Bye Runs </td><td>Total Bye Runs</td></tr>
    <tr><td>Total Penalty Runs </td><td>Total Penalty Runs</td></tr>
    <tr><td>Total Wickets Taken/Lost </td><td>Total Wickets down in the match</td></tr>
</table>

Batting and Bowling Statistics were calculated for each match per inning such as

<table>
    <tr><th>Features</th><th>Formula</th><th>Description</th></tr>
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

Other Match level statistics were calculated such as
 
<table>
    <tr><th>Features</th><th>Description</th><th></tr>
    <tr><td>Home_team_Win</td><td>Did Home Team Win the Match then 1</td></tr>
    <tr><td>Away_Team_Win</td><td>Did Away Team Win the Match then 1</td></tr>
    <tr><td>Home_Toss_Win</td><td>Did Home Team Win the Toss then 1</td></tr>
    <tr><td>Away_Toss_Win</td><td>Did Away Team Win the Toss then 1</td></tr>
    <tr><td>Home_Toss_Bat</td><td>Did Home Team Win the Toss and elect to Bat then 1 else 0</td></tr>
    <tr><td>Away_Toss_Bat</td><td>Did Away Team Win the Toss and elect to Bat then 1 else 0</td></tr>
</table>







