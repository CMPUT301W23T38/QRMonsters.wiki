<html>
<body>

# User Stories and Rationales
## Risk levels:
* Low: Nice to have features
* Medium: App quality improvement but not critical
* High: Key feature of the app; must be done right
## Story Points:
* Story points have been estimated depending on three factors: work complexity, amount of work, and uncertainty
* Work complexity accounts for how many features in the app are affected, or have to be taken into account when implementing the user story
* Amount of work accounts for the time taken to implement a user story
* Uncertainty accounts for how to clear is it to develop the features required to implement a user story
* The story points range from 1 to 5
* 1: low work complexity; a low amount of work; very little (or no) uncertainty
* 2: low work complexity; a medium amount of work; very little (or no) uncertainty
* 3: medium work complexity; a medium amount of work; slight uncertainty
* 4: high work complexity; a high amount of work; a medium level of uncertainty
* 5: high work complexity; a high amount of work; high uncertainty

## **Actors:**

* Player: a person who plays the game
* Explanation: We called them players, users in rationale below. They are people who use and test our app.
* Owner: the entity that owns the infrastructure that the game runs on.
* Explanation: This is the developers of the app. We decide whether the features are useful, should keep or be removed.

## **Glossary:**
* QR Code: a scannable code, either a barcode, a QR code, or other code scannable by Zebra crossing libraries or google QR code scanning libraries.
* Explanation: Quick Response Code. We using SHA-256 hash for calculating the contents. 

## **Player**

<!--StartFragment-->
US 01.01.01 | ID: 001
-- | --
Requirement: | As a player, I want to add new QR codes to my account.
Rationale: | I want to store all QR codes I scanned and save them.
Risk level: | High
Story Points: | 3
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 01.02.01 | ID: 002
-- | --
Requirement: | As a player, I want to see what QR codes I have added to my account.
Rationale: | I can check my QR codes and show it to other players.
Risk level: | High
Story Points: | 4
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 01.03.01 | ID: 003
-- | --
Requirement: | As a player, I want to remove QR codes from my account.
Rationale: | Because some of those QR codes may contain same contents. I want to delete the duplicate part.
Risk level: | High
Story Points: | 3
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 01.04.01 | ID: 004
-- | --
Requirement: | As a player, I want to see my highest and lowest scoring QR codes.
Rationale: | I want to analyze how the scores made of and go for the ones have higher scores.
Risk level: | Medium
Story Points: | 2
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 01.05.01 | ID: 005
-- | --
Requirement: | As a player, I want to see the sum of scores of QR codes that I have scanned.
Rationale: | I want to compare my scores with other players.
Risk level: | High
Story Points: | 2
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 01.06.01 | ID: 006
-- | --
Requirement: | As a player, I want to see the total number of QR codes I have scanned.
Rationale: | I want to compare the total number of scans I made with other players.
Risk level: | High
Story Points: | 2
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 01.07.01 | ID: 007
-- | --
Requirement: | As a player, I want to see other player’s profiles
Rationale: | I want to check other players' profiles to see if I can recognize them.
Risk level: | High
Story Points: | 2
Status: | Incomplete
<!--EndFragment-->
## **Game QR Codes**
<!--StartFragment-->
US 02.01.01 | ID: 011
-- | --
Requirement: | As a player, I want to be able to scan QR codes and record a photo of the location or object, and the geolocation of the location or object.
Rationale: | So I can collect points and record the place I went to. 
Risk level: | High
Story Points: | 5
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 02.02.01 | ID: 012
-- | --
Requirement: | As a player, I want to be able to comment on QR codes.
Rationale: | I can comment on QR codes so everyone else who has been here can see my comments.
Risk level: | Medium
Story Points: | 3
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 02.03.01 | ID: 013
-- | --
Requirement: | As a player, I want to be able to browse QR codes that other players have scanned.
Rationale: | I want to check where everybody else went to.
Risk level: | Medium
Story Points: | 3
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 02.04.01 | ID: 014
-- | --
Requirement: | As a player, I want to see that other players have scanned the same QR code.
Rationale: | I want to know who come to this place before I did.
Risk level: | Medium
Story Points: | 3
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 02.05.01 | ID: 015
-- | --
Requirement: | As a player, I want QR codes to have a unique human readable name.
Rationale: | I want to be able to verbally/textually communicate a QR code I have collected
Risk level: | Medium
Story Points: | 2
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 02.06.01 | ID: 016
-- | --
Requirement: | As a player, I want to see a visual representation of a QR code relatively unique to that QR code.
Rationale: | I want a visual way to describe a QR code I have collected
Risk level: | Low
Story Points: | 4
Status: | Incomplete
<!--EndFragment-->
## **Player profile**
<!--StartFragment-->
US 04.01.01 | ID: 017
-- | --
Requirement: | As a player, I want a profile with a unique username and my contact information.
Rationale: | People can memorize me quickly and find me easily.
Risk level: | High
Story Points: | 5
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 04.02.01 | ID: 018
-- | --
Requirement: | As a player, I do not want to log into my application using a username and password as my device can identify me.
Rationale: | I don't want to waste time on logging in.
Risk level: | High
Story Points: | 5
Status: | Incomplete
<!--EndFragment-->
## **Searching**
<!--StartFragment-->
US 05.01.01 | ID: 019
-- | --
Requirement: | As a player, I want to search for other players by username.
Rationale: | I want to find my friend easily but don't have to meet in person and scan codes.
Risk level: | High
Story Points: | 4
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->
US 05.02.01 | ID: 020
-- | --
Requirement: | As a player, I want to search for nearby QR codes by using geolocation.
Rationale: | I want to quickly earn points and go place directly.
Risk level: | High
Story Points: | 5
Status: | Incomplete
<!--EndFragment-->
## **Location**
<!--StartFragment-->
US 06.01.01 | ID: 021
-- | --
Requirement: | As a player, I want to see a map of geo-locations of nearby QR codes.
Rationale: | So that I can collect QR codes nearby for points
Risk level: | High
Story Points: | 5
Status: | Incomplete

<!--EndFragment-->
## **Scoring**
<!--StartFragment-->

US 07.01.01 | ID: 022
-- | --
Requirement: | As a player, I want to see game-wide high scores of all players.
Rationale: | So I can keep track of my high score in comparison to other players
Risk level: | Low
Story Points: | 2
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->

US 07.02.01 | ID: 023
-- | --
Requirement: | As a player, I want an estimate of my ranking for the highest scoring unique QR code.
Rationale: | I want a quantitative value corresponding to my personal QR collection relative to the player base
Risk level: | Low
Story Points: | 2
Status: | Incomplete
<!--EndFragment-->
## **Privacy**
<!--StartFragment-->

US 08.01.01 | ID: 024
-- | --
Requirement: | As a player, I don’t want the actual code recorded. E.g., so I can scan and score my vaccine passport.
Rationale: | I don't want unnecessary sensitive information stored on my account.
Risk level: | High
Story Points: | 4
Status: | Incomplete
<!--EndFragment-->

<!--StartFragment-->

US 08.02.01 | ID: 025
-- | --
Requirement: | As a player, I want to be able to decline recording geolocation for privacy reasons.
Rationale: | I don't want unnecessary sensitive information stored on my account.
Risk level: | High
Story Points: | 4
Status: | Incomplete
<!--EndFragment-->
## **Owner**
<!--StartFragment-->

US 09.01.01  | ID: 026
-- | --
Requirement: | As an owner, I don’t want to store big images online.
Rationale: | I do not want to have to maintain a large and costly database
Risk level: | High
Story Points: | 5
Status: | Incomplete
<!--EndFragment-->






</body>
</html>