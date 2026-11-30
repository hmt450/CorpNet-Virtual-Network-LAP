# CorpNet-Virtual-Network-LAP
<img width="1527" height="853" alt="virtualbox-vms bng- 01" src="https://github.com/user-attachments/assets/ad825573-f2ad-40e4-aebf-b6c3b5860fb0" />
Configured three virtual machines (FS-Server, IT-Client, and HR-Client) inside an isolated VirtualBox Internal Network (CorpNet).


### 2. Server Static IPv4 (192.168.10.1)
<img width="812" height="612" alt="server-ip-png-02" src="https://github.com/user-attachments/assets/e66bfbac-b725-4d4d-8e52-39303d2473f0" />
Assigned static IPv4 address 192.168.10.1 (255.255.255.0) to FS-Server to act as the core network server.


### 3. Client Static IPv4 (192.168.10.20)
<img width="635" height="510" alt="client-ip png-03" src="https://github.com/user-attachments/assets/e1589a43-be87-427d-8d43-98c850a907e1" />
Configured static IPv4 address 192.168.10.20 (255.255.255.0) on IT-Client within the same 192.168.10.0/24 subnet.


### 4. Windows Firewall ICMPv4-In Rule
<img width="810" height="607" alt="firewall-icmp png-04" src="https://github.com/user-attachments/assets/13024b29-667c-4c77-8870-fbb015f7ae67" />
Enabled the File and Printer Sharing (Echo Request - ICMPv4-In) rule in Windows Defender Firewall to allow ping diagnostics.


### 5. Ping Connectivity Check (0% Loss)
<img width="813" height="613" alt="ping-success png-05" src="https://github.com/user-attachments/assets/cf791515-ce3f-4207-8104-41e1540b346f" />
Verified end-to-end network connectivity across the virtual machines using ping with 4 packets sent/received and 0% packet loss.
