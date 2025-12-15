# TCPChatSystem

## Description
TCPChatSystem is a simple client-server chat application using TCP sockets. Client1 connects to Server1 and Client2 connects to Server2. Messages are sent and received in real-time, demonstrating basic network communication, socket programming, and two-way data exchange.

## Architecture
- **Client1**: Connects to Server1 and sends/receives messages.
- **Client2**: Connects to Server2 and sends/receives messages.
- **Server1**: Listens on port 6001, handles messages from Client1.
- **Server2**: Listens on port 6002, handles messages from Client2.

## Technologies Used
- Python
- TCP Sockets
- Client-Server Architecture

## How to Run
1. Run Server1 on port 6001.
2. Run Server2 on port 6002.
3. Run Client1 and connect to Server1.
4. Run Client2 and connect to Server2.
5. Exchange messages in real-time.

## Notes
- The system supports real-time chat between clients.
- Each server handles one client at a time.
- Designed for educational purposes to demonstrate TCP socket communication.
