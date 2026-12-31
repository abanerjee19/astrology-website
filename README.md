AstroWeb - Full-Stack Astrology Application
A modern, responsive web application designed to provide personalized astrological insights, daily horoscopes, and compatibility analysis.

Tech Stack
Frontend
React

HTML5 / CSS3

Backend- Node.js
Express

Database
MongoDB

Features
Daily Horoscopes: Accurate daily predictions based on zodiac signs.

Compatibility Matcher: Compare charts to see relationship synergy.

User Profiles: Save favorite readings and specific chart details.

Setup Instructions
Prerequisites
Make sure you have Node.js and MongoDB installed on your machine.

Installation
Clone the repository:

Bash
git clone https://github.com/abanerjee19/astrology-website.git
Navigate to the project directory and install dependencies for both server and client:

Bash
cd astrology-website
npm install
# If you have separate client/server folders
cd client && npm install
cd ../server && npm install
Set up your environment variables:
Create a .env file in the server directory and add your MongoDB URI.

Code snippet
PORT=5000
MONGO_URI=your_mongodb_connection_string
Running the Application
Start the server and client concurrently:

Bash
npm run dev
