# Open System Interconnection Model (OSI)

## TLDR
> A logical model for how network system are supposed to communicate with each other
break down different components of network communication and place them into 7 layers

# #7 Application Layer

- the layer that **end user (applications)** interact with: web browsers, skype, outlook, etc.
- HTTP/S, FTP, TELNET

# #6 Presentation Layer

- the layer where the **Operating System** is on

# #5 Session Layer

- the layer that deals with the communication, creating a session between the 2 computers
- authentication / authorisation
- opens up the session between 2 computers

# #4 Transport Layer

- decides how much information should be sent at one time
- **windowing**
- how large a block of information should be sent, etc.
- TCP (with acknowledgement) / UDP (no acknowledgement -> video streaming, gaming, etc.)

# #3 Network Layer

- layer where **routers** operate at
- **IP addresses** are at the Network layer
- DNS, default gateway, subnet masks reside here
- the "routing" layer

# #2 Data Link Layer

- layer that **switchers** operate at
- **MAC (Media Access Control)** addresses reside here 
- Every networking device has an individual MAC address associated with it
- Address Resolution Protocol

# #1 Physical Layer

- the physical parts that link computers together: cables, radio signals, optical 
- wiring and cabling

```
Please     (Physical Layer)
Do         (Data Link Layer)
Not        (Network Layer)
Tell       (Transport Layer)
secret     (Session Layer)
Password   (Presentation Layer)
Anyone     (Application Layer)
```

- https://www.youtube.com/watch?v=HEEnLZV2wGI
- https://www.youtube.com/watch?v=vv4y_uOneC0