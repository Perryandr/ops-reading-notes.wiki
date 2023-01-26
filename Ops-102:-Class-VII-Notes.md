#SSH Protocol

**What is SSH?**
SSH - Secure shell
- A method for remote log in. 
- Provides several methods for strong authentication, and it protects commications security and integrity with a strong encryption. 
- It is a secured alternative compared to telnet or insecure file transfer (FTP) methods. 

**The Protocol is used in Corporate networs for:**
- Providing secure access for users and automated processes
- Interactice and automated file transfers.
- Issuing remote commands. 
- Managing networks infrastructure and other mission-critical system components. 

**SSH works by**
- Client initiates the connection by contacting the server.
- Server sends a public key.
- The two systems negotiate parameters and open secure channel.
- User login to server host operating system.

- During negoation, both systems agree on symmetric encryption algorithm to be used and generate the encryption key that will be used. The traffic is protected with strong encryption algorithms such as AES (Advanced Encryption Standard), and the SSH protocol also includes a mechanism that ensures the integrity of the transmitted data by using standard hash algorithms (such as SHA-2 Standard hashing algorithm).
- SFTP (SSH File Transfer Protocol) is the most widely used SFTP today. It runs over SSH. 





    What is the Secure Shell (SSH) Protocol?
    - A secured method for two machine to connect remotely. 

    What are the typical uses of the SSH protocol?
    - SSH is used for secure transmissions, server hardware, router management, virualization machines, and operating systems.

    How does the SSH protocol work?
    - SSH works by creating encryption keys and using it to secure information between two computers. It starts when a client messages the server requesting permission to talk. From here the server sends a public key. The systems will talk until they reach an agreement and then they are able to talk securely. 

    How is the data kept safe when transmitted between the SSH client and server?
    - The data is encrypted and can only be read with an encryption key that is specific to that connection.

    What is SFTP?
    - STFP stands for Secured file transfer protocol. A way to send files that are protected from onlookers.


##What is RDP?


What is Windows Remote Desktop Connection?

- Windows Remote Desktop Connection uses RDP to give a user remote access to a computer in a different location. The two machines must have a connection through a network or internet and certain ports must be open. 

What is RDP?
- Remote Desktop Portocol. It allows users to be remote and still see/use Windows on a different location. 
    What is the RDP port number?

What is the RDP port number?
- We need to activate TCP/UDP port 3389 to allow RDP connections over the internet.  


