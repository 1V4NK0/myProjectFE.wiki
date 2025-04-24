Welcome to the Front End project wiki!

Overview
- A personal diary application built with Ionic/Angular that combines diary management with daily inspirational content from ZenQuotes API.

How to run
 - Install ionic cli if not installed: npm install -g @ionic/cli
 - Clone the repo from the github: git clone https://github.com/1V4NK0/myProjectFE.git
 - Install npm if not installed using node.js: https://nodejs.org/
 - Install all the dependencies by running this command: npm i
 - Go to the server folder to run node.js server: cd server
 - Run server by using this command: node index.js
 - Go back to the src folder and run this command: ionic serve

Features 
 - View Entries: Click any card to see full entry
 - Add Entry: Click "Add Log" button to create new entry
 - Delete Entry: Open entry and click delete button
 - Preview: Cards show shortened content with "..."
 - Quote of the Day: Fresh inspiration daily
 - Random Quotes: Get different quotes anytime
 - Quote Images: Visual inspiration
 - Supabase as a backend to store your diary securely
 - Toast capacitor to enhance UI/UX
 - node.js server to handle API requests


Note: one of the requirements was to use data persistence using IonicStorageModule and I've decided to go further and set up my own backend to make it more interesting, I hope it's no problem. 
