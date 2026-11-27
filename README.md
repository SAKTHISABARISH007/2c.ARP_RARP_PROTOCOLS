# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:

1. Start the program.
2. Create a socket and establish a connection with the server.
3. Get the IP address for ARP or MAC address for RARP.
4. Send the address to the server.
5. Receive the corresponding MAC address for ARP or IP address for RARP.
6. Display the received result.
7. Close the socket connection.

## Server:

1. Start the program.
2. Create a socket and bind it to the required port.
3. Listen and accept the client connection.
4. Maintain a table containing corresponding IP and MAC addresses.
5. Receive the IP address or MAC address from the client.
6. Search the table for the corresponding address.
7. Send the mapped MAC address for ARP or IP address for RARP to the client.
8. Close the socket connection.
## PROGRAM - ARP
server:
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("ARP Server is running...")

# IP-MAC address mapping
arp_table = {
    "192.168.1.10": "AA:BB:CC:DD:EE:01",
    "192.168.1.20": "AA:BB:CC:DD:EE:02",
    "192.168.1.30": "AA:BB:CC:DD:EE:03"
}

while True:
    c, addr = s.accept()
    print("Client connected:", addr)

    ip = c.recv(1024).decode()

    if ip in arp_table:
        mac = arp_table[ip]
        c.send(mac.encode())
    else:
        c.send("IP address not found".encode())

    c.close()
```
client:
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

ip = input("Enter IP address: ")

s.send(ip.encode())

mac = s.recv(1024).decode()

print("MAC Address:", mac)

s.close()
```
## OUPUT - ARP
<img width="1920" height="1080" alt="Screenshot 2026-11-23 084853" src="https://github.com/user-attachments/assets/d4cbcaef-7101-4cb1-a9da-3edefa2d0782" />

## PROGRAM - RARP
server:
```
import socket

s = socket.socket()
s.bind(('localhost', 8001))
s.listen(5)

print("RARP Server is running...")

# MAC-IP address mapping
rarp_table = {
    "AA:BB:CC:DD:EE:01": "192.168.1.10",
    "AA:BB:CC:DD:EE:02": "192.168.1.20",
    "AA:BB:CC:DD:EE:03": "192.168.1.30"
}

while True:
    c, addr = s.accept()
    print("Client connected:", addr)

    mac = c.recv(1024).decode().upper()

    if mac in rarp_table:
        ip = rarp_table[mac]
        c.send(ip.encode())
    else:
        c.send("MAC address not found".encode())

    c.close()
```
client:
```
import socket

s = socket.socket()
s.connect(('localhost', 8001))

mac = input("Enter MAC address: ")

s.send(mac.encode())

ip = s.recv(1024).decode()

print("IP Address:", ip)

s.close()
```
## OUPUT -RARP
<img width="1920" height="1080" alt="Screenshot 2026-11-23 085244" src="https://github.com/user-attachments/assets/f6fce760-ad67-45bc-89a7-76db7934f15e" />

## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
