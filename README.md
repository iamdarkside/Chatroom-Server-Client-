# Chatroom Server‑Client (Java)

This repository hosts a simple chatroom application built in Java.  
It includes both a server and multiple clients communicating using sockets and threads.  
The project demonstrates the basics of **network programming**, **concurrency**, and **real-time communication** in Java.

---

## Project Overview

A central server listens for client connections and handles each connected client via a dedicated thread.  
Clients send messages to the server; the server forwards (broadcasts) those messages to all currently connected clients.  
This enables real‑time, multi‑user chatroom functionality.

---

## Features

- Support for **multiple clients** connecting at the same time  
- Real‑time **broadcasting** of messages: every message from a user is sent to all other users  
- Threading: each client handled in its own thread to avoid blocking  
- Basic handling of client disconnects so the system continues working when one client leaves  
- Simple command-line / console interface (no GUI)

---

## How It Works

1. The server (in `Server.java`) starts up and listens on a configured port.  
2. When a client connects, the server creates a new thread to manage that client.  
3. Clients send text messages to the server over sockets.  
4. The server receives each message and sends it out to all connected clients.  
5. Clients listen for incoming messages and display them in their console.

---

## Technologies Used

- Java SE  
- `java.net.ServerSocket` and `java.net.Socket` for networking  
- `Thread` or `Runnable` for handling concurrency  
- Input/output streams for communication between clients and server

---

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 8 or above  
- An environment capable of compiling and running Java from the command line or via an IDE (IntelliJ IDEA, Eclipse, NetBeans, etc.)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/iamhamidhosseini/Chatroom-Server-Client-.git


Running the Server

Compile and run Server.java:
```
javac Server.java
java Server
```

Running a Client

Open a new terminal (or IDE console) and run:

```
javac Client.java
java Client
```

Project Structure

Chatroom-Server-Client-/
│
├── Server.java         # Main server application
├── Client.java         # Client program for connecting to the server
├── Client2.java        # Optional second client implementation
├── README.md           # Project documentation
└── Final Chatroom.zip  # Archive containing packaged version or resources


Learning Objectives

This project was created to practice and demonstrate:

Building socket-based applications in Java

Understanding the client-server model

Using threads to handle multiple connections concurrently

Applying event-driven programming and I/O stream handling

--------------------------------------------------------------------------

Potential Improvements

Add a graphical user interface (GUI) for the client

Implement user authentication and nicknames

Store chat history (in memory or database)

Enable private messaging between clients

Improve error handling and logging

Use configurable server settings (IP, port) instead of hardcoded values

Replace per-thread model with a thread pool for scalability
