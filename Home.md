Welcome to the FTP wiki!
1.	INTRODUCTION

The File Transfer Protocol (FTP) is a standard network protocol used to transfer computer files between a client and server on a computer network.
FTP may run in active or passive mode, which determines how the data connection is established. In both cases, the client creates a TCP control connection from a random, usually an unprivileged, port N to the FTP server command port 21.
•	In active mode, the client starts listening for incoming data connections from the server on port M. It sends the FTP command PORT M to inform the server on which port it is listening. The server then initiates a data channel to the client from its port 20, the FTP server data port.
•	In situations where the client is behind a firewall and unable to accept incoming TCP connections, passive mode may be used. In this mode, the client uses the control connection to send a PASV command to the server and then receives a server IP address and server port number from the server, which the client then uses to open a data connection from an arbitrary client port to the server IP address and server port number received. 
	
The objectives of FTP are 1) to promote sharing of files (computer programs and/or data), 2) to encourage indirect or implicit (via programs) use of remote computers, 3) to shield a user from variations in file storage systems among hosts, and 4) to transfer data reliably and efficiently.  FTP, though usable directly by a user   at a terminal, is designed mainly for use by programs.
	
1.	FUNCTIONAL REQUIREMENTS
1.1	COMMANDS
In this section, the list of all commands implemented will be discussed.
Minimum Implementation as per specification is:
•	TYPE - ASCII Non-print
•	MODE - Stream
•	STRUCTURE - File
•	COMMANDS - USER, QUIT, PORT, TYPE, MODE, RETR, STOR, NOOP.

The default values for transfer parameters are:
•	TYPE - ASCII Non-print(A), Binary(I)
•	MODE - Stream

Apart from the above, the following additional commands have been implemented.
COMMANDS – PASS, PASV, LIST, CWD, DELE, MKD	

Thus, the implemented client’s commands are: 
USER <SP> <username> <CRLF>
PASS <SP> <password> <CRLF>
CWD <SP> <pathname> <CRLF>
PASV <CRLF>
TYPE <SP> <type-code> <CRLF> 
RETR <SP> <pathname> <CRLF>
STOR <SP> <pathname> <CRLF>
RNFR <SP> <pathname> <CRLF>
RNTO <SP> <pathname> <CRLF>
DELE <SP> <pathname> <CRLF>
MKD <SP> <pathname> <CRLF>
LIST [<SP> <pathname>] <CRLF>

<SP>: the space character
<CRLF>: The carriage return and line feed (Enter keystoke)

1.2	STATUS CODES

In this section, all the status codes implemented for the FTP-Server and client will be discussed. Along with the description of what each status code stands for.
Numeric order list of Reply Codes from server:
•	200 Command okay. Processing.
•	202 Command not implemented, superfluous at this site.
•	211 System status, or system help reply.
•	220 Service ready for new user.
•	225 Data connection open; no transfer in progress.
•	226 Closing data connection.
•	Requested file action successful (for example, file transfer or file abort).
•	227 Entering Passive Mode (h1,h2,h3,h4,p1,p2).
•	230 User logged in, proceed.
•	250 Requested file action okay, completed.
•	331 User name okay, need password.
•	332 Need account for login.
•	425 Can't open data connection.
•	426 Connection closed; transfer aborted.
•	450 Requested file action not taken. File unavailable (e.g., file busy).
•	501 Syntax error in parameters or arguments.
•	502 Command not implemented.
•	530 Not logged in.
•	551 Requested action aborted: page type unknown.
•	552 Requested file action aborted.
•	Exceeded storage allocation (for current directory or dataset).

2.	MUTUAL EXCLUSION & SYNCHRONIZATION

Concurrency handling
Semaphore synchronization construct will provide mutual exclusion and conditional synchronization.

Counting Semaphore
A semaphore is a variable or abstract data type that is used to control access to a common resource by multiple processes in a concurrent system such as FTP. Semaphores which allow an arbitrary resource count are called counting semaphores.
A counting semaphore is a synchronization object that is initialized with an integer value and then accessed through two operations, named P and V. These operations are sometimes called down and up, decrement and increment, or wait and signal, respectively.
The value of the semaphore S is the number of units of the resource that are currently available. The P operation wastes time or sleeps until a resource protected by the semaphore becomes available, at which time the resource is immediately claimed. The V operation is the inverse: it makes a resource available again after the process has finished using it. One important property of semaphore S is that its value cannot be changed except by using the V and P operations.
A simple way to understand wait (P) and signal (V) operations is:
wait: If the value of semaphore variable is not negative, decrements it by 1. If the semaphore variable is now negative, the process executing wait is blocked (i.e., added to the semaphore's queue) until the value is greater or equal to 1. Otherwise, the process continues execution, having used a unit of the resource.
signal: Increments the value of semaphore variable by 1. After the increment, if the pre-increment value was negative (meaning there are processes waiting for a resource), it transfers a blocked process from the semaphore's waiting queue to the ready queue.

