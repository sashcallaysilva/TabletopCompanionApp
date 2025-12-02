# Tabletop Companion App | A Brief Description
## Authors
Ishaan Katyal, Kevin Mitchell, Luke Mayer, Sebastian ashcallay, Siddarth K. Singh
University of Maryland, College Park
Dec. 2024

## Goal and Inspiration
The idea of this app was to serve as a companion app for the popular tabletop game Dungeons and Dragons, focused on increasing accessibility and covenience when dealing with a decent amount of setup and materials.

The main features of this app include an customizable board/map, a dice simulator, and a flexible inventory/stats page.

## 🎯 Customizable Map
	•	Build grid-based maps with custom dimensions
	•	Add, move, and remove characters and tiles
	•	Zoom and drag with `InteractiveViewer` for smooth navigation
	•	Automatically saves map state so progress isn’t lost
	•	View quick stat summaries for any character placed on the board

## 🎲 Dice Simulator
	•	Select from a list of common D&D dice (d4–d20, etc.)
	•	Roll dice with a button tap or by shaking your phone (see last 15 seconds of gameplay)
	•	Clean UI using `ChoiceChips` for fast selection

## 📜 Inventory & Stats Pages
	•	Browse default characters or create your own with detailed attributes
	•	Full character editing: name, class, stats, weapons, abilities, etc.
	•	Stats stored using a local SQL database (`sqflite`)
	•	Inventory tools for tracking items and currency
	•	Bonus spell management page for keeping track of spell slots

## 🎮 How Everything Plays Out Together
	•	Create and customize characters → manage their stats and inventory
	•	Design a game map → place your characters into the world
	•	Roll dice while playing → no physical components needed
	•	Save everything → resume gameplay anytime
