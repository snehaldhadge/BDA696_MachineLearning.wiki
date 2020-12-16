## Feature Creation
Deliveries contain ball-by-ball data for all the IPL matches. First step was to aggregate the data to get match level statistics per inning such as:
<table>
    <tr><th>Features</th><th>Description</th></tr>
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
    <tr><th>Features</th><th>Description</th></tr>
    <tr><td>Home_team_Win</td><td>Did Home Team Win the Match then 1</td></tr>
    <tr><td>Away_Team_Win</td><td>Did Away Team Win the Match then 1</td></tr>
    <tr><td>Home_Toss_Win</td><td>Did Home Team Win the Toss then 1</td></tr>
    <tr><td>Away_Toss_Win</td><td>Did Away Team Win the Toss then 1</td></tr>
    <tr><td>Home_Toss_Bat</td><td>Did Home Team Win the Toss and elect to Bat then 1 else 0</td></tr>
    <tr><td>Away_Toss_Bat</td><td>Did Away Team Win the Toss and elect to Bat then 1 else 0</td></tr>
</table>

## Feature Engineering

Steps:
1. Rolling Batting Average were calculated for Home and Away team for all the matches played previously.
2. Rolling Bowling Average were calculated for Home and Away team for all the matches played previously.
3. Rolling Other Statistics such as Average number of previous wins, Average number of Toss Wins, Average Wins by batting first.
4. Difference in the performance of HomeTeam and AwayTeam were taken to determine performance of HomeTeam over AwayTeam

### [Next Step: Feature Importance](https://github.com/snehaldhadge/BDA696_MachineLearning/wiki/IPL-Project-Feature-Engineering)





