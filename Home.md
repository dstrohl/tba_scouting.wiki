This is a proposal for a scouting engine for thebluealliance.com.  Everything below is only at initial concept stage, so feel free to suggest better approaches.

# High level overview:

## Overall Goals:
This system would provide for a centralized scouting engine that would:
 
* Reduce the time needed in many cases to scout at matches by combining common data from other teams.
* Provide for a base platform that teams can learn and experiment with different scouting approaches, without having to write the back end for the data or the front end for capturing the data.
* Provide another method for teams to help each other by comparing scouting information, sharing scouting tasks (without necessarily having to use the same approaches), and sharing their approaches.

Note: Team accounts are based on an account name, and not directly linked to team numbers, so team 12345 could have two team accounts, or a team account may not be created at all for a team.  This reduces the need to actually validate that a user taking team 12345 is actually from team 12345, and not from team 12346.  This also reduces the need to have to "unlock" a team account if all account holders graduate or leave the team.

For some ideas of future development and where this could go, see [[Potential Future Directions|Potential-Future-Directions]]

## The site would allow teams to:

### Pre-Season:
* Create a team account
* Create personal accounts for scouts
* Identify custom metrics to scout for
* Scout teams based on initial info (you tube videos, in person visits, etc)
* Create custom algorithms for team rankings (see below for more info) by creating a script that defined the calculation for each ranking.
* Test their ranking calculation against prior years games. (as much as possible)

### In Season:
* Add ranking metrics based on watching teams via video or in-person.

### During Qual Matches:
* Have an easy web based interface for scouts to capture information with.
* Capture match data as well as general data.
* Share the work of capturing certain common data points such as per team scoring.

### During Alliance Selection:
* Quickly view rankings of the available teams.
* Quickly determine which teams to select (if possible, automatically remove teams already selected)
* Merge rankings with alliance co-teams to select the third (and fourth) teams.

### Post Game:
* determine the accuracy of their ranking algorithm and compare that accuracy to other teams. 

## Ranking Metrics:

### Historical Metrics:
These are metrics that are based on the historical performance of a team, these should also be able to be reduced based on the age, so the win/loss record for last season counts more than the win/loss record for 2 seasons ago, etc.

* Age of the team
* past win/loss record (for x years)
* past team ranking (for x years)
* past team awards (for x years)

### Standard Metrics:
These are normal metrics already captured by tba.  They would not need to be entered normally unless that match was not entering them.  Any standard metrics entered could be used, but would be overwritten by "official scores" if/when those are entered.

* Match Scores
* ranking points
* awards
* etc...

### Open Quantitative Match Metrics
These are metrics that are not normally captured during a match, but are clearly understood by all and would be pre-defined at the beginning of the year.  These can be entered by anyone, and metrics are shared across the platform.  So, if one team enters a score for x, all teams can use that score.  These also are quantitative in nature.  If there are discrepancies, any metrics entered by that team would be used by that team, and if no metrics are entered by a team, then that team would use an average of all other metrics entered.

* Team scoring
* Breakdown on field (reliability)
* Penalty Flags

### Open Quantitative Robot Flags
These would be flags indicating the capabilities of a robot, do they climb, can they shoot, etc...  These could be entered again by anyone, and again, if a team enters data, they would always use that data, if not, they would use the average of other team's entries.

* Robot can shoot
* Robot can climb

### Closed Metrics
These are metrics that are specific to a team and are not shared with other teams.  These could be either qualitative OR quantitative, and per match, or once per season.  Some examples of these might be:

* Helpfulness of team
* Team fit with my team
* Interest in aligning
* Speed per match
* db value of teams cheering section
* expected reliability of robot.

## Rankings

### General Concepts:

* The system would be able to track multiple rankings (to be able to compare ranking approaches, but also to be able to have a different ranking for a second alliance member and third member if needed).
* The system would allow a team to share their ranking approach if they wished and make it public.
* The system would have at least one default public ranking approach that anyone could look at. (using OPR?)
* With each metric, the team has the option of defining what to do if it is not defined; do not include it in ranking calculations, include it as 0, replace it with the average, replace it with "x", 
* The ranking engine should allow doing test runs by creating a list of team scores and seeing how they rank, or comparing against prior performance.
* The scripting language used must be able to handle normal statistical approaches for calculating rankings, while also being simple enough to handle simple approaches.
* The ranking engine must be able to recover from (and report back to team on) invalid calculations or calculations that are taking too much time to process. 