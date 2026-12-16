# Pitch-Hitter-Tracker

A pitch-by-pitch charting app for baseball games: count, pitch type, location, batted-ball spray charts,
pitcher and hitter stats, opponent scouting, and Google Docs pitching/hitter chart export.

Single file, no build step: open `index.html` in a browser. Outside Claude, games save to that browser's
local storage; inside Claude it syncs through the artifact database and can export to Google Docs.
