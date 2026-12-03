Anime Tracker

A custom ServiceNow app to track anime watching progress.

Built by Ala Mohamed, Dec 2026, in a personal ServiceNow PDI.

ServiceNow Certified System Administrator (CSA), passed Oct 27, 2026.

What it does

Track the anime you have watched, are watching, and want to watch.

Anime Information table — Title, Genre, Status, Total Episodes, Episodes Watched, Rating, Summary, Notes

Anime Progress table — Anime (reference), Status, Episode Watched, Date Watched, Rating, Notes

Related list linking Anime Progress to each Anime Information record

What I built

Record Producer — Add New Anime
  Title, Genre, Status, Total Episodes, Summary.
  
  Creates an Anime Information record.
  
Flow Designer flow — Auto-create Anime Progress

  Trigger: Record Created on Anime Information.
  
  Auto-creates an Anime Progress record, with Anime = the new anime, Status = the new anime's status, Episode Watched = 0.
  
Business Rule — Auto-set Watched when finished

  On Anime Progress, Before Update.
  
  Caps Episode Watched at Total Episodes, and sets Status to Watched when Episode Watched equals Total Episodes.
  
Client Script — Show Rating only when Watched

  On Anime Progress, onLoad.
  
  Shows Rating only when Status is Watched, hides it otherwise.
  
Script Include — AnimeProgressUtils

  getProgressPercent(animeId) — Episodes Watched / Total Episodes x 100, rounded.
  
  Tested: Chainsaw Man, 12/12, returned 100%.
  
UI Action — Track Progress

  On Anime Information, opens a pre-filled Anime Progress record.
  
Import
  14 anime imported with Load Data and a Transform Map, Coalesce on Title.
Files
anime-tracker-update-set.xml — the full exported update set for this app, Anime Tracker Update Set, scope x_2334757_anime_0, version 1.0.0.
How to install the update set

In ServiceNow, go to All > Retrieved Update Sets.

Click Import Update Set from XML, and upload anime-tracker-update-set.xml.

Open the retrieved update set and click Preview, then Commit.

Open the Anime Tracker application and test Add New Anime.

Status

Working end-to-end, tested Dec 2, 2026.

Next: a dashboard / reports by Status, Genre, and rating.
