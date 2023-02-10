# SMB Ports
A detailed description of ports 445 and 139.

## What is SMB?
- SMB stands for Server Message Block protocol.
- It is a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network. 
- It can also carry transaction protocols for authenticated inter-process communication. 
- Its a way for computers to talk to each other. 

## How does SMB protocol work?
- SMB works through a client-server approach.
- The client makes specific requests and the server responds accordingly. This is called a response-request protocol.
- Once connected, it enables users or applications to make requests to a file server and access resources like printer sharing, mail slots, and named pipes on the remote server.
- In short, it allows a user to open, read, move, create, and update files on the remote server. 

### History
- SMB was originally designed at IBM with the design to run on top of NetBIOS over TCP/IP using IP port 129 and UDP ports 137 and 138.
- in 96, MS worked to rename SMB to CISF (common internet file system), add new features and support, and move  SMB to port 445.

## What are ports 139 and 445?
- SMB is a network file sharing protocol that requires an open port. SMB ports are generally 139 and 445. 
- 139 is SMB dialects that talk over NetBIOS. 445 is SMB talking over the internet.


## Keeping Ports 139 and 445 Secure
- These ports generally remain open to allow communication, but there are ways to protect yourself.
- Do not expose SMB ports to the public.
- Patch everything, do not let any applications be exposed to old versions riddled with security vulnerabilities. 
- Use a firewall or Endpoint protection. VPNs can also be great to protect traffic.




