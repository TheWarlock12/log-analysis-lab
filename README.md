# log-analysis-lab
I suppose I write what I think is wrong here.
1. There are a bunch of weird source ports, most are 192.168.1 subnet, the weird ones involve 170.17 subnets, as well as 127 subnets. 
2. The destination IPs are all quite varied and don't have much patterns that I can deduce except for closely repeated such as 111.221.29.254 block, or 162.159 block. There is a weird mask in here on line 46-48. What's a mask doing in the destination IP?
3. There are some huge files being transferred, most notiably lines, 1, 27, 37, 38, 52-55, 76-78, 81-83 
what does someone need to do with tens of thousands of bytes of data? They aren't that common, so it stands to reason these are outliers.
4. I didn't recognize any pattern between the deny vs allow logs. I'm sure there is something there. The verfy fact that there are denied connections implies that someone didn't think it was safe on their end.
5. All of these logs are taken within five minutes of each other, so time isn't that big of a factor, rapidly repeated attemps however from the same source and or destination like lines 67-73 are very concerning though.
6. There are some strange/non-standard ports that are used. Port 1433 is for SQL from Microsoft for client connections, its well-known and frequently targeted by attackers. lines 76-78
7. 81-83 lines are weird, 9200 is used for Elasticsearch for client COmm over HTTP, but there is precident for it being a security risk port, allowing attackers to access or modify data. This is within the Etheral range and uncommonly used.
8. Lines 36, port 1900 used with SSDP and Universal plug and play, notorious for being hackable. And a vactor for  security issues.
9. Port 137 used for NetBIOS name service, but being a legacy port and system, its recommended to be blocked by the firewall, strange that there is a connection here, even though the destination and source ports are within our "safe" subnet. Line 42
10. Line 43 has Port 138 often used for legacy SMB protocols. Being enabled is a security risk.

## Issue 0

 **Log Entries:**

 ```plaintext
ip
 ```

 **Description of log entries:** 

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

## Issue 1

 **Log Entries:**

 ```plaintext
 2023-02-17 09:35:44 172.17.96.63 172.17.96.255 UDP 137 Allow 234
 ```

 **Description of log entries:** Unfamiliar IP addresses, local host traffic on unusual port (137).

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

## Issue 2

 **Log Entries:**

 ```plaintext
2023-02-17 09:34:01 192.168.1.211 62.128.197.131 UDP 51820 Allow 1440
 ```

 **Description of log entries:** Traffic through unusual port (51820)

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.


## Issue 3

 **Log Entries:**

 ```plaintext
2023-02-17 09:33:54 192.168.1.24 216.58.194.206 TCP 443 Allow 752489  
 ```

 **Description of log entries:** Very large amounts of data moving through host traffic.

 **Reason for Concern:** Potential rogue process or large download.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** DDoS attack or zombification, command and control attack, or legitimate service.

 ## Issue 4

 **Log Entries:**

 ```plaintext
2023-02-17 09:34:51 192.168.1.66 142.250.186.78 TCP 993 Allow 7345
 ```

 **Description of log entries:** Traffic through unusual port (993)

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

 ## Issue 5

 **Log Entries:**

 ```plaintext
2023-02-17 09:35:04 192.168.1.161 204.141.42.39 UDP 5060 Allow 5720
 ```

 **Description of log entries:** Traffic through unusual port (5060)

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.
 
 ## Issue 6

 **Log Entries:**

 ```plaintext
2023-02-17 09:35:21 192.168.1.76 23.2.16.65 UDP 8000 Allow 1104
 ```

 **Description of log entries:** Traffic through unusual port (8000)

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

 ## Issue 7

 **Log Entries:**

 ```plaintext
2023-02-17 09:35:36 192.168.1.163 13.107.246.57 TCP 443 Allow 73240
 ```

 **Description of log entries:** Very large amounts of data moving through host traffic.

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

 ## Issue 8

 **Log Entries:**

 ```plaintext
2023-02-17 09:36:23 192.168.1.229 239.255.255.250 UDP 1900 Allow 459
 ```

 **Description of log entries:** Traffic through unusual port (1900) as well as strange destination IP, looks like a mask.

 **Reason for Concern:** Potential rogue process or misconfiguration.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

 ## Issue 9

 **Log Entries:**

 ```plaintext
2023-02-17 09:37:17 192.168.1.150 162.159.134.234 TCP 443 Allow 70136
2023-02-17 09:37:21 192.168.1.150 162.159.135.234 TCP 443 Allow 39621
2023-02-17 09:37:27 192.168.1.150 162.159.130.233 TCP 443 Allow 72643 
2023-02-17 09:37:30 192.168.1.150 162.159.133.232 TCP 443 Allow 35982
```

 **Description of log entries:** Repeated attempts, allowed through, that extract/transfer large amounts of data onto different network with similar subnets. 

 **Reason for Concern:** Potential rogue process or misconfiguration, zombification or DDoS attack via botnet.
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

 ## Issue 10

 **Log Entries:**

 ```plaintext
2023-02-17 09:38:24 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:31 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:39 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:46 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:53 192.168.1.72 111.221.29.254 TCP 443 Deny 0
 ```

 **Description of log entries:** Repeatedly denied entries on suspicious forigein host. 

 **Reason for Concern:** Potential rogue process or misconfiguration. 
 
 **Potentail Impact:** Could indicate data exfiltration or unathorized access. Potentail DoS attack attempts.

 **Possible explainations:** Misconfiguration, command and control attack, or legitimate service.

