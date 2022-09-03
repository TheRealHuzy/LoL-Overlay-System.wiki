### Quick Disclaimer
The length of the setup process depends on the prerequisites that you do or do not meet. The setup process is described from the point where you meet all requirements and for each not met there is a separate guide in continuation. All requirements are listed before the guide so you can check if you meet all the requirements before following the guide. If you do not plan to use this application and just want to test it but do not meet the first 3 requirements, I would strongly suggest you reconsider.

## LoL Overlay System (LOS) setup guide
### Requirements
* [1] Riot Games account
* [2] installed League of Legends
* [3] League of Legends Summoner Name 
* [4] unique Summoner Name
* [5] valid Riot API Key

### Steps
* download the compressed file from [here](https://github.com/TheRealHuzy/LoL-Overlay-System/blob/main/LOS%20download/LoL%20Overlay%20System.rar)
* extracted the file in desired location
* run the LOS.exe file (black-blue icon with white circle)
* enter League Client location if you wish that League Client is started with LOS Application
* enter valid Riot API Key
* enter Summoner Name
* wait for the application to download and compress all the assets
* you are all set, good job

### Tips
* if overlay menu appears on the top left of the screen instead on the League Client go to the system tray, right click the LOS icon and press restart
* make sure League Client is not minimized if you have started the client before LOS application

***

## [1] Riot games account setup guide
### Steps
* go to this [page](https://auth.riotgames.com/login)
* press create account on the bottom part of the form
* follow the instructions

***

## [2] Install League of Legends guide
### Steps
* go to this [page](https://signup.leagueoflegends.com/en-pl/signup/redownload?locale_referrer=en_US)
* choose a region on the top right
* if you are unsure of which region to pick go to this [page](https://www.novint.com/what-server-should-i-play-on-league-of-legends/) to help you decide
* press download for windows (LOS application uses Windows API so it will not work on other operating systems)
* wait for the application to download
* run the downloaded '.exe' file

***

## [3] Summoner name creation guide
### Steps
* open League Client for the first time
* you will be prompted to enter summoner name
* enter the desired summoner name
* follow the instructions
* wait for the game to patch in client

***

## [4] Check for unique Summoner Name guide
### Steps
* go to this [page](https://eune.op.gg)
* select the correct region
* enter your summoner name
* if you get the correct account information you have a unique name
* if you do not, follow the last guide on this page marked with number [6], make sure you have a valid Riot API Key from guide [5]

***

## [5] Getting valid Riot API Key guide
### Steps
* go to this [page](https://developer.riotgames.com)
* press login on the top right
* enter the requested information
* accept prompted rules
* press regenerate API Key at the bottom of the page
* you can copy your new API key from the textbox in the middle

***

## [6] Getting the correct summoner data guide
### Description
With the introduction of auto generated summoner code for Riot Games account which used to be League of Legends account there is a possibility that certain summoner names are the same and riot API is returning only the first one found. If that is the case for you, you are unlucky in this situation and LOS application will not show the correct data for you out of the box. However, there is a workaround which will require some additional effort on your end. Everything you need to do is described in this guide below.

### Making sure you need to follow this guide
* to confirm riot API might be returning the wrong data follow the guide [3]
* check if the showed data on the web page is the same as in your lol client
* check if spelling on search result is the same and/or the summoner level is the same

### Preparation
* this guide assumes the following:
  * you have a developer account and API key that is ready (not expired)
  * you tried LOS App and are getting the incorrect data for your summoner name
  * you tried getting information for another summoner name that gets the correct data showed

* if you do not meet any or some of the requirements please do the undone from the list
  * follow the guide numbered [5] to get a valid Riot API Key
  * run LOS App, fill in the requested information and try getting data for your summoner name in champion select
    * make sure you add 4 bots to your side if you are entering the custom game
  * if you are getting the wrong data, try another summoner name for which you can confirm the correct results

***

### Disclaimer
* your summoner name in this guide is related to the summoner name for which you can confirm the correct results from riot API
* new name in this document is related to your summoner name that riot API is not returning correctly

* each step contains a 4 letter title of the current action followed by additional information or description
* if some of the titles are not obvious, here is a description of titles representing the following actions:  
  * CHEC - check  
  * CHNG - change  
  * COPY - copy  
  * FIND - find  
  * FINN - finish  
  * GOTO - go to  
  * OPEN - open  
  * PAST - paste  
  * PRES - press  
  * RUNN - run  
  * RENM - rename  
  * SAVE - save  
  * SETT - set  
  * SRCH - search  
  * TYPE - type  
  * WRIT - write  
* steps from 1. to 7. can be done in league client as well
* step 6. additional info: if there are no such games use another account or play one game together with an acount for which you
  can confirm the correct results from riot API 

***

### Steps
 1. GOTO -> this [page](https://eune.op.gg)
 2. SETT -> region you play in
 3. TYPE -> your summoner name
 4. PRES -> ENTER
 5. PRES -> if your data is not up-to-date -> Update
 6. FIND -> game where you played together 
 7. WRIT -> count number from the last game to the one you played together including those games
 8. GOTO -> this [page](https://developer.riotgames.com/apis#summoner-v4/GET_getBySummonerName)
 9. FIND -> /lol/summoner/v4/summoners/by-name/{summonerName} REST
10. TYPE -> under PATH PARAMETERS -> VALUE -> your summoner name
11. SETT -> SELECT REGION TO EXECUTE AGAINST -> region you play in
12. PRES -> Execute Request
13. COPY -> under RESPONSE BODY attribute -> puuid
14. GOTO -> this [page](https://developer.riotgames.com/apis#match-v5/GET_getMatchIdsByPUUID)
15. FIND -> /lol/match/v5/matches/by-puuid/{puuid}/ids REST
16. PAST -> under PATH PARAMETERS -> copied puuid (from step 13.)
17. SETT -> under QUERY PARAMETERS if your number (from step 7.) is greater then shown -> count -> set it to that number
18. SETT -> SELECT REGION TO EXECUTE AGAINST -> region you play in
19. PRES -> Execute Request
20. COPY -> under RESPONSE BODY -> count from top match id on the list and stop at your number (from step 7.) -> "REGION_SOMENUMBERS"
21. GOTO -> this [page](https://developer.riotgames.com/apis#match-v5/GET_getMatch)
22. FIND -> /lol/match/v5/matches/{matchId} REST
23. PAST -> under PATH PARAMETERS -> copied match id (from step 20.)
24. SETT -> SELECT REGION TO EXECUTE AGAINST -> region you play in
25. PRES -> Execute Request
26. COPY -> under RESPONSE BODY -> attribute metadata -> attribute participants (multyple ids)
27. GOTO -> this [page](https://developer.riotgames.com/apis#summoner-v4/GET_getByPUUID)
28. FIND -> /lol/summoner/v4/summoners/by-puuid/{encryptedPUUID} REST
29. PAST -> under PATH PARAMETERS -> encrypted puuid (one of from step 26.)
30. SETT -> SELECT REGION TO EXECUTE AGAINST -> region you play in
31. PRES -> Execute Request
32. CHEC -> under RESPONSE BODY -> if attribute name is the one you are looking for
33. COPY -> if no  (from step 32.) -> repeat from step 29. with other encrypted puuid
          | if yes (from step 32.) -> under RESPONSE BODY -> copy attribute -> id
34. GOTO -> install location of LOS
35. SRCH -> file base.txt
36. OPEN -> base.txt
37. FIND -> end of file, scroll to the right
38. COPY -> ,{"summonerId":"###YourEncryptedID###","summonerName":"###YourSummonerName###"}
39. PAST -> in base.txt file -> copied stuff (from step 38.) after >> "} << and before >> ]} <<
39. PAST -> copied encripted id (from step 33.[yes case]) and replace ###YourEncryptedID###
40. WRIT -> the summoner name you searched for and replace ###YourSummonerName###
41. SAVE -> save the document
42. COPY -> any ChamptionData file with .hz extention
43. PAST -> paste the file in the same folder
44. RENM -> rename the copied file to ChamptionDataNewSummonerName.hz where NewSummonerName is your new name (same name you wrote
	    in step 40., including whitespaces if you have those)
45. RUNN -> run the LOS app
46. CHNG -> go to the options and change the Active Summoner to the new one
47. PRES -> update button near active summoner
48. FINN -> if you have done everything correctly, new correct data should now be shown in champion select
	    you can try going to custom game, adding 4 bots to your team and check if your champion pick has correct data