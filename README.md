# Chat-app
Real-time web chat application built with Node.js, Express, and Socket.io featuring instant messaging, room/user events, and live updates without page reloads.

# Real-Time Chat Web Application

A bidirectional real-time messaging web application built with **Node.js**, **Express**, and **Socket.io**. Designed for low-latency client-server communication, it allows multiple users to join rooms, exchange messages instantaneously, and see live connection updates without refreshing the browser.

## Features
* **Instant Bidirectional Messaging:** Real-time message broadcasting across connected clients using WebSockets via Socket.io.
* **Room & User Event Handling:** Supports joining chat rooms and dynamically broadcasts user join/leave notifications.
* **Dynamic Frontend Updates:** Updates the DOM in real time as messages and system events arrive, keeping the interface responsive with zero page reloads.
* **Clean Architecture:** Separates server-side socket event handling from lightweight, vanilla frontend scripts.

## Tech Stack
* **Backend:** Node.js, Express.js
* **Real-Time Communication:** Socket.io
* **Frontend:** HTML5, CSS3, Vanilla JavaScript

## Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) (v16 or higher recommended) and `npm` installed on your machine.

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/xureh/](https://github.com/xureh/)<Chat-app>.git
   cd <Chat-app>
