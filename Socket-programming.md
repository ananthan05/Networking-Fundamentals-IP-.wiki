Task 1

Simple socket program for the communication between single client and single sever without in any encryption(one way)

```
server.py

import socket

# Create a socket object
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define the server address and port
server_address = ('127.0.0.1', 12343)

# Bind the socket to the server address and port
server_socket.bind(server_address)

# Listen for incoming connections (max 1 connection in this example)
server_socket.listen(1)

print("Server is waiting for a connection...")

# Accept a client connection
client_socket, client_address = server_socket.accept()

print("Client connected from:", client_address)

# Receive data from the client and display it
while True:
    data = client_socket.recv(1024)
    if not data:
        break
    print("Received from client:", data.decode('utf-8'))

# Close the client and server sockets
client_socket.close()
server_socket.close()
```

```
client.py
import socket

# Create a socket object
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define the server address and port to connect to
server_address = ('127.0.0.1', 12343)

# Connect to the server
client_socket.connect(server_address)

# Get user input for the message
while True:
  message = input("Enter your message: ")
  # Send the user-entered message to the server
  client_socket.send(message.encode('utf-8'))
  if message == 'exit':
     break
# Close the client socket
client_socket.close()
```
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/75409cda-6ca9-4073-aabd-778c7145cfea)
