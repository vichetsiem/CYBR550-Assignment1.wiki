Welcome to the CYBR550-Assignment1 wiki!

**Command Line Arguments:**

Your server and client code must be executed from the command line as follows:
./server <server port> <password> <input file>
The password corresponds to the correct password the client has to transmit in order
for the server to consider a valid login. The input file is the path to the file that the
server will send to the client.
./client <server name> <server port> <clientpwd1> <clientpwd2> <clientpwd3> <output file>
The three passwords correspond to the passwords used in each of the three attempts the
client uses to login. Note that once a correct password is transmitted, no further login
attempts are needed and the remaining password entries are ignored. The output file
argument is the file name to assign to the file the server will send to the client

**Output messages:**

You must print to the screen (STDOUT) the messages “OK” or “ABORT” depending
on whether your application finishes correctly or terminate unexpectedly. Note that this
information must be printed by both the client and the server programs.
a. Print the message “OK” in case your application finishes correctly. This is the case
when the server is able to completely send the file to the client and the digest sent
by the server matches the digest of the file received by the client
b. Print the message “ABORT” in case an error occurs. Two examples of erroneous
situations are: (i) the digest of the file the client receives differs from the digest sent
by the server; (ii) the client or server receives an unexpected packet.

**Problem statement: UDP client/server binaries in C**

http://kurser.iha.dk/ee-ict-master/tisgrau01/nse/nse_exercises.html#ex3

**Example of Switch Case with Break in For Loop**

http://www.golangprograms.com/golang-package-examples/example-of-switch-case-with-break-in-for-loop.html

**Go by Example: Command-Line Arguments**

https://gobyexample.com/command-line-arguments

**Implementing UDP vs TCP in Golang**

http://www.minaandrawos.com/2016/05/14/udp-vs-tcp-in-golang/

