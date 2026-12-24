Project Title: IPL Auction Analytics Dashboard: Squad Selection & Budget Insights

Description
This project analyses an IPL player auction and the squad selected from it. The raw Excel file had 150 player records. After cleaning, 100 players remained, and a 15-player squad was chosen from them within a 100 Cr budget. An interactive Power BI dashboard shows the squad's composition, spending and player performance, and lets a user pick any selected player to see their full profile.

Tools Used

Microsoft Excel: data cleaning, rating formulas and team selection
Power BI Desktop: data modelling, DAX measures and the dashboard visuals
Power Query: data type setup and loading of the two sheets
DAX: measures and the combined rating column

Data

Source: IPL_Auction_Players_Raw.xlsx
IPL_Auction_Cleaned: 100 players with country, role, matches, innings, runs, strike rate, fours, sixes, wickets, economy, bowling average and a rating.
Selected_Team: 15 players with role, rating and budget (in crore).

Data Preparation

Removed duplicate records by ID and player name, and removed non-cricketers, which reduced 150 rows to 100.
Calculated a rating for each player by role: batting rating for batsmen and wicketkeepers, bowling rating for bowlers, and all-rounder rating for all-rounders.
Combined the three ratings into one column: Rating = COALESCE([Batting_Rating],[Bowling_Rating],[All-Rounder_Rating]).
Selected the 15-player squad and recorded each player's role, rating and budget.
Replaced placeholder text with blanks and set numeric columns to number types.

Data Model
Selected_Team[Player_Name] is linked to IPL_Auction_Cleaned[Player_Name] (one to one, cross-filter direction Both), so selecting a player filters both tables. Name capitalisation differences are ignored.

DAX Measures

Total Runs = SUM(IPL_Auction_Cleaned[Runs])
Total Wickets = SUM(IPL_Auction_Cleaned[Wickets])
Avg Rating = AVERAGE(IPL_Auction_Cleaned[Rating])
Budget Used = SUM(Selected_Team[Budget])
Remaining Budget = 100 - [Budget Used]
Team Total Rating = SUM(Selected_Team[Rating])

Dashboard Features

Cards: Players, Total Runs, Total Wickets, Avg Rating, Budget Used, Remaining Budget, Team Total Rating
Player slicer: lists only the 15 selected players, and choosing one updates the whole page.
Player details panel: country, role, matches, innings, runs, strike rate, fours, sixes, wickets, economy, bowling average and rating
Bar charts: average rating by role, budget by player, and top run scorers
Pie charts: players by role, and budget share by role

Key Findings

15 players were selected for 83 Cr, leaving 17 Cr unused.
The squad has 5 batsmen, 5 bowlers, 3 all-rounders and 2 wicketkeepers, with 7 Indian and 8 overseas players.
Budget by role: batsmen 35 Cr (42%), bowlers 28 Cr (34%), all-rounders 11.25 Cr (14%), wicketkeepers 8.75 Cr (10%).
Matheesha Pathirana (15 Cr) and Faf du Plessis (14 Cr) took about 35% of the spend, and du Plessis has the highest rating (82.3).
Ajinkya Rahane was the best value, at 1.25 Cr for the highest run total in the squad (5,367).
Sunil Narine leads the squad with 209 wickets.
The squad's total rating is about 1,044.7, an average of about 69.6 per player.

Limitations

The 100 Cr budget and the crore unit are assumptions.
Ratings are calculated differently by role, so cross-role comparison is only approximate.
The data covers past career statistics and doesn't predict future performance.
