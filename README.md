# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.
P
## PROGRAM - ARP
server.py
```
import socket

# ARP Table (IP -> MAC)
arp_table = {
    "192.168.1.1": "AA:BB:CC:DD:EE:01",
    "192.168.1.2": "AA:BB:CC:DD:EE:02",
    "192.168.1.3": "AA:BB:CC:DD:EE:03"
}

s = socket.socket()
s.bind(("localhost", 9000))
s.listen(1)

print("ARP Server Ready...")
c, addr = s.accept()
print("Connected to", addr)

while True:
    ip = c.recv(1024).decode()

    if not ip:
        break

    print("Requested IP:", ip)

    mac = arp_table.get(ip, "IP not found")
    c.send(mac.encode())

c.close()
s.close()
```
client.py

```
import socket

c = socket.socket()
c.connect(("localhost", 9000))

ip = input("Enter IP address: ")
c.send(ip.encode())

mac = c.recv(1024).decode()
print("MAC Address:", mac)

c.close()
```
## OUPUT - ARP
## PROGRAM - RARP
server.py
```
import socket

# RARP Table (MAC -> IP)
rarp_table = {
    "AA:BB:CC:DD:EE:01": "192.168.1.1",
    "AA:BB:CC:DD:EE:02": "192.168.1.2",
    "AA:BB:CC:DD:EE:03": "192.168.1.3"
}

s = socket.socket()
s.bind(("localhost", 9001))
s.listen(1)

print("RARP Server Ready...")
c, addr = s.accept()
print("Connected to", addr)

while True:
    mac = c.recv(1024).decode()

    if not mac:
        break

    print("Requested MAC:", mac)

    ip = rarp_table.get(mac, "MAC not found")
    c.send(ip.encode())

c.close()
s.close()
```
client.py
```
import socket
c = socket.socket()
c.connect(("localhost", 9001))
mac = input("Enter MAC address: ")
c.send(mac.encode())
ip = c.recv(1024).decode()
print("IP Address:", ip)
c.close()
```
## OUPUT -RARP
## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
