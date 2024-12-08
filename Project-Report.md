# Project Overview

This project aims to develop an online version of the classic board game Gomoku (Five In A Row). The game was implemented using modern web technologies including Vite for fast development and build processes, React for the user interface, Express.js for handling API routes and WebSocket for bi-directional communications. The game features real-time online gameplay, matchmaking, user authentication, and a ranking system.

# Objectives

* Create an engaging and interactive online version of Gomoku that allows players to compete with others in real-time.  
* Implement a responsive and user-friendly interface using React, ensuring the game can be played on various devices including desktops, tablets, and smartphones.  
* Develop a robust backend using Express.js to handle game logic, player authentication, and real-time communication via WebSocket.  
* Ensure smooth real-time gameplay by leveraging WebSocket for low-latency communication between players.

# Tech Stack

**Vite**: Frontend build tool  
**React.js**: Component library  
**Express.js**: Node.js web application framework  
**TailwindCSS**: Utility-first CSS framework  
**Socket.io**: WebSocket library  
**SQLite**: Lightweight database

# 

# Architecture

![Architecture](https://i.imgur.com/MVT0oYB.jpeg)

Three main components: Clients, Server, and Database.

## 1\. Clients

The players interact with the game through web browsers. Each browser runs a React.js application, which serves as the game’s user interface. The clients are responsible for displaying the game board and handling user interactions.

The React.js app interacts with the server for:

- Authentication  
- Loading available rooms.  
- Create/join game rooms.  
- Making moves during the game.

## 2\. Server

The server responsible for handling game logic, session management, and communication between clients. It consists of:  
Express.js App:  
Provides a REST API for handling standard HTTP requests like listing rooms and load initial room state.  
Manages user sessions and shares with WebSocket.

WebSocket:  
Enables real-time, bi-directional communication between clients and the server.  
Managing game state updates (like moves in the game) and ensuring synchronization between players.

## 3\. Database

Room Data:  
Available rooms, ongoing games  
Users in the rooms  
Game Data: Stores game-specific details like board state, turn player, winner.  
User Session:   
Tracks player sessions, ensuring that the game state is consistent when players reconnect.

## Interaction Flow

Player 1 and Player 2 open the game in their browsers.  
The server creates the sessions or reads from old ones and binds the WebSocket connection.   
The React.js App communicates with the server to fetch and display game rooms.  
During the game, moves are sent via WebSocket to the server, which updates the database and broadcasts the new state across clients in real time.

# Future Improvements

## Frontend Development

Configuration  
Allow the user to set game board size and player color.

User Interface  
Make the game board responsive on mobile devices and resize-able on desktop.  
Allow exiting the room or leaving (surrendering) the game.  
Allow playing multiple games in a single room.

## Backend Development

### Game Logic

Ranking system.

### Database Integration

Store user profiles, game history, and rankings in a database (SQLite or PostgreSQL).

### Authentication & Security

User Authentication  
Implement secure user login and registration using some SaaS (e.g. Firebase Authentication)

### Deployment and Maintenance

Deployment  
Host the frontend on a platform like Firebase App Hosting, leveraging their CDN capabilities for fast content delivery or simply at home on my NAS.  
Deploy the backend on a service like Heroku, AWS, or DigitalOcean or at home on my NAS.

Scalability  
Continuous Integration/Continuous Deployment (CI/CD)

# Conclusion

Although there are many additional features left to be implemented, the core functionality of the project is complete. In the end, I have learnt how to utilize and integrate WebSocket for applications that require real-time interaction.
