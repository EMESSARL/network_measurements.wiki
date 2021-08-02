Welcome to the network_measurements wiki!
# Explanation of some features of this repository
## Get function
Get is a method to retrieve a file, whose name is entered as a parameter of the command (see the Readme for an example of application), from the server to the client. In order to perform this operation, several sub-operations are performed on both the server and the client side
### Client
From the name of the file received as parameters, create a message which is a data structure composed as follows:
- type of command (here Get)
- the size of the received parameter
- the parameter itself.
This message, once created, is sent to the server using the **msg_send** function whose body is defined in the *message.c* file.
### Server
The server receives the message sent by the client. It calls the **handle_msg** function in the *message.c* file and then fills in the result fields of the above-mentioned message after having opened the file received as a parameter. When the opening fails then the sending operation fails. Otherwise the data from the opening is sent back to the client.