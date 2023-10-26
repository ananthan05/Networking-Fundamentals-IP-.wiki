# TASK 1 : Socket program for the communication between single client and single sever without in any encryption(one way)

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
![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/753a6340-499e-4990-b590-04f0e4ffcedf)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/75409cda-6ca9-4073-aabd-778c7145cfea)

## TASK 2 : Socket program for the communication between single client and single sever with rsa encryption (one way)

```
rsaserver.py

import socket
import rsa  # Ensure you have the rsa package installed

# Generating the public key and the private key
public_key, private_key = rsa.newkeys(2048)

# Save the public key and private key to files
with open("public.pem", "wb") as f:
    f.write(public_key.save_pkcs1("PEM"))

with open("private.pem", "wb") as f:
    f.write(private_key.save_pkcs1("PEM"))

# Create a socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to a specific address and port
server_address = ('localhost', 12345)
server_socket.bind(server_address)

# Listen for incoming connections
server_socket.listen(1)

print("Waiting for a connection...")

# Accept a connection
client_socket, client_address = server_socket.accept()
print(f"Connection from {client_address}")

while True:
    # Receive data from the client
    data = client_socket.recv(1024)

    # Check if there is no more data
    if not data:
        break

    # Load the private key from file
    with open("private.pem", "rb") as f:
        private_key = rsa.PrivateKey.load_pkcs1(f.read())

    # Decrypt the received data using the private key
    plain_text = rsa.decrypt(data, private_key)

    # Print the decrypted message
    print(f"Received: {plain_text.decode()}")

# Close the client and server sockets
client_socket.close()
server_socket.close()
```

```
rsaclient.py

import socket
import rsa  # Make sure to have the rsa package installed

# Create a socket
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Server address and port
server_address = ('localhost', 12345)

# Connect to the server
client_socket.connect(server_address)

while True:
    # Get user input for the message
    message = input("Enter a message: ")
    
    # Store the original message to check for the 'exit' condition
    msg = message
    
    # Load the server's public key from the 'public.pem' file
    with open("public.pem", "rb") as f:
        public_key = rsa.PublicKey.load_pkcs1(f.read())
    
    # Encrypt the message using the server's public key
    encrypted_message = rsa.encrypt(message.encode(), public_key)
    
    # Send the encrypted message to the server
    client_socket.send(encrypted_message)
    
    # Check if the user entered 'exit' to exit the loop
    if msg == 'exit':
        break

# Close the client socket
client_socket.close()
```

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/30c82270-cecb-45c9-b32f-d936dda6e0f9)

![image](https://github.com/ananthan05/networking-fundamentals/assets/140697378/89c03a02-215a-421d-9e39-b98da5f231aa)



