# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
**Experiment: Basic Networking Commands and Router Configuration**

**Aim:**

To understand and execute basic networking commands such as `tcpdump`, `netstat`, `ifconfig`, `nslookup`, and `traceroute`. Also, to capture Ping and Traceroute PDUs using a network protocol analyzer.

**Description:**

This experiment focuses on understanding network configuration commands, switching between Privileged Mode and Normal Mode, configuring router interfaces, and saving the configuration to flash memory or permanent memory.

**Topics Covered:**

1. **Configuring the Router Commands**
2. **General Commands to Configure Network**
3. **Privileged Mode Commands of a Router**
4. **Router Processes and Statistics**
5. **IP Commands**
6. **Other IP Commands** (e.g., `show ip route`, etc.)

## Output
## netstat
```
PS C:\Users\Praveen S\OneDrive\networking cmds> netstat -an

Active Connections

  Proto  Local Address          Foreign Address        State
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING
  TCP    0.0.0.0:5040           0.0.0.0:0              LISTENING
  TCP    0.0.0.0:7680           0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49664          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49665          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49666          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49667          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49668          0.0.0.0:0              LISTENING
  TCP    0.0.0.0:49672          0.0.0.0:0              LISTENING
  TCP    127.0.0.1:4343         0.0.0.0:0              LISTENING
  TCP    127.0.0.1:4449         0.0.0.0:0              LISTENING
  TCP    127.0.0.1:5141         0.0.0.0:0              LISTENING
  TCP    127.0.0.1:5141         127.0.0.1:53127        ESTABLISHED
  TCP    127.0.0.1:15152        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:46753        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:46760        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:46934        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:46935        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:46935        127.0.0.1:53120        ESTABLISHED
  TCP    127.0.0.1:49669        127.0.0.1:49670        ESTABLISHED
  TCP    127.0.0.1:49670        127.0.0.1:49669        ESTABLISHED
  TCP    127.0.0.1:49674        127.0.0.1:49675        ESTABLISHED
  TCP    127.0.0.1:49675        127.0.0.1:49674        ESTABLISHED
  TCP    127.0.0.1:51779        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:51780        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:51781        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:51782        0.0.0.0:0              LISTENING
  TCP    127.0.0.1:53114        127.0.0.1:53115        ESTABLISHED
  TCP    127.0.0.1:53115        127.0.0.1:53114        ESTABLISHED
  TCP    127.0.0.1:53116        127.0.0.1:53117        ESTABLISHED
  TCP    127.0.0.1:53117        127.0.0.1:53116        ESTABLISHED
  TCP    127.0.0.1:53118        127.0.0.1:53119        ESTABLISHED
  TCP    127.0.0.1:53119        127.0.0.1:53118        ESTABLISHED
  TCP    127.0.0.1:53120        127.0.0.1:46935        ESTABLISHED
  TCP    127.0.0.1:53127        127.0.0.1:5141         ESTABLISHED
  TCP    127.0.0.1:53263        0.0.0.0:0              LISTENING
  TCP    169.254.92.62:139      0.0.0.0:0              LISTENING
  TCP    169.254.92.62:7680     169.254.176.162:54947  TIME_WAIT
  TCP    169.254.92.62:55472    169.254.19.108:7680    TIME_WAIT
  TCP    172.30.224.1:139       0.0.0.0:0              LISTENING
  TCP    [::]:135               [::]:0                 LISTENING
  TCP    [::]:445               [::]:0                 LISTENING
  TCP    [::]:7680              [::]:0                 LISTENING
  TCP    [::]:49664             [::]:0                 LISTENING
  TCP    [::]:49665             [::]:0                 LISTENING
  TCP    [::]:49666             [::]:0                 LISTENING
  TCP    [::]:49667             [::]:0                 LISTENING
  TCP    [::]:49668             [::]:0                 LISTENING
  TCP    [::]:49672             [::]:0                 LISTENING
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:49357  [64:ff9b::8c52:711a]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:49899  [2606:4700:440b::6812:2715]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:50194  [64:ff9b::491:b24]:443  TIME_WAIT
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:51490  [2603:1040:a06:6::1]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:51494  [2603:1040:a06:3::13]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:51495  [2603:1040:a06:6::]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:51835  [64:ff9b::142a:415c]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:51981  [2606:4700:4409::ac40:961c]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:51982  [64:ff9b::14b8:af0f]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:52493  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:52494  [64:ff9b::14b8:af0f]:443  TIME_WAIT
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:54317  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:54864  [2a04:4e42:4f::684]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:55466  [2600:1901:0:47fc::]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:55661  [2606:4700:440b::6812:2715]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:57544  [2603:1040:a06:6::]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:57593  [2001:4860:4860::6464]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:57650  [2001:4860:4860::6464]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:58103  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:59676  [2001:4860:4845:400::]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:61126  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:62106  [2606:50c0:8000::154]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:63909  [2001:4860:4860::64]:443  TIME_WAIT
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:64226  [2606:4700:440b::6812:2715]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:64467  [2a06:98c1:3108::6812:299e]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:64468  [2606:4700:4408::ac40:9bd1]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:64518  [2404:6800:4003:c1c::bc]:443  ESTABLISHED
  TCP    [2403:8600:c090:53:6d19:1fa7:2a24:4624]:64739  [2404:6800:4000:1025::54]:443  ESTABLISHED
  UDP    0.0.0.0:53             *:*                    
  UDP    0.0.0.0:5050           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5353           *:*                    
  UDP    0.0.0.0:5355           *:*                    
  UDP    0.0.0.0:52224          *:*                    
  UDP    0.0.0.0:52225          *:*                    
  UDP    0.0.0.0:61742          *:*                    
  UDP    0.0.0.0:61743          *:*                    
  UDP    0.0.0.0:64961          *:*                    
  UDP    127.0.0.1:1900         *:*                    
  UDP    127.0.0.1:49664        127.0.0.1:49664        
  UDP    127.0.0.1:63876        *:*                    
  UDP    169.254.92.62:137      *:*                    
  UDP    169.254.92.62:138      *:*                    
  UDP    169.254.92.62:1900     *:*                    
  UDP    169.254.92.62:63875    *:*                    
  UDP    172.30.224.1:137       *:*                    
  UDP    172.30.224.1:138       *:*                    
  UDP    172.30.224.1:1900      *:*                    
  UDP    172.30.224.1:63877     *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5353              *:*                    
  UDP    [::]:5355              *:*                    
  UDP    [::]:52225             *:*                    
  UDP    [::]:61744             *:*                    
  UDP    [::]:64961             *:*                    
  UDP    [::1]:1900             *:*                    
  UDP    [::1]:63873            *:*                    
  UDP    [fe80::32e1:26e8:a25a:57e%16]:1900  *:*                    
  UDP    [fe80::32e1:26e8:a25a:57e%16]:63872  *:*                    
  UDP    [fe80::f03b:399c:2a1d:8567%41]:1900  *:*                    
  UDP    [fe80::f03b:399c:2a1d:8567%41]:63874  *:*                    
```
## ipconfig
```
PS C:\Users\Praveen S\OneDrive\networking cmds> ipconfig

Windows IP Configuration


Wireless LAN adapter Local Area Connection* 9:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . : 

Wireless LAN adapter Local Area Connection* 10:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . : 

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : 
   IPv6 Address. . . . . . . . . . . : 2403:8600:c090:53:e224:92f5:b575:36a3
   Temporary IPv6 Address. . . . . . : 2403:8600:c090:53:6d19:1fa7:2a24:4624
   Link-local IPv6 Address . . . . . : fe80::32e1:26e8:a25a:57e%16
   Autoconfiguration IPv4 Address. . : 169.254.92.62
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Default Gateway . . . . . . . . . : fe80::eedd:24ff:fe3d:cef1%16

Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . : 

Ethernet adapter vEthernet (WSL (Hyper-V firewall)):

   Connection-specific DNS Suffix  . : 
   Link-local IPv6 Address . . . . . : fe80::f03b:399c:2a1d:8567%41
   IPv4 Address. . . . . . . . . . . : 172.30.224.1
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . : 
```
## ping google.com
```
PS C:\Users\Praveen S\OneDrive\networking cmds> ping google.com

Pinging google.com [2404:6800:4007:802::200e] with 32 bytes of data:
Reply from 2404:6800:4007:802::200e: time=31ms 
Reply from 2404:6800:4007:802::200e: time=69ms 
Reply from 2404:6800:4007:802::200e: time=526ms 
Reply from 2404:6800:4007:802::200e: time=11ms 

Ping statistics for 2404:6800:4007:802::200e:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 11ms, Maximum = 526ms, Average = 159ms
```

## tracert google.com
```
PS C:\Users\Praveen S\OneDrive\networking cmds>     tracert google.com

Tracing route to google.com [2404:6800:4007:802::200e]
over a maximum of 30 hops:

  1     7 ms     7 ms     7 ms  2403:8600:c090:53::1 
  2     *        *        *     Request timed out.
  3     *        *        *     Request timed out.
  4     *        *        *     Request timed out.
  5     *        *        *     Request timed out.
  6    84 ms    73 ms     8 ms  maa03s23-in-x0e.1e100.net [2404:6800:4007:802::200e] 

Trace complete.
```

## nslookup
```PS C:\Users\Praveen S\OneDrive\networking cmds> nslookup google.com
Server:  UnKnown
Address:  2403:8600:c090:42:a000::200
```

## getmac
```
PS C:\Users\Praveen S\OneDrive\networking cmds> getmac

Physical Address    Transport Name                                            
=================== ==========================================================
74-D4-DD-CF-7C-AD   Media disconnected                                        
FC-6D-77-8B-B7-76   \Device\Tcpip_{9E491D70-0BF1-4A00-84E2-98A9124CF8BD} 

```

## hostname
```
PS C:\Users\Praveen S\OneDrive\networking cmds> hostname
DESKTOP-TN2AUV0
```

## nbtstat
```
PS C:\Users\Praveen S\OneDrive\networking cmds> nbtstat

Displays protocol statistics and current TCP/IP connections using NBT
(NetBIOS over TCP/IP).

NBTSTAT [ [-a RemoteName] [-A IP address] [-c] [-n]
        [-r] [-R] [-RR] [-s] [-S] [interval] ]

  -a   (adapter status) Lists the remote machine's name table given its name
  -A   (Adapter status) Lists the remote machine's name table given its
                        IP address.
  -c   (cache)          Lists NBT's cache of remote [machine] names and their IP addresses
  -n   (names)          Lists local NetBIOS names.
  -r   (resolved)       Lists names resolved by broadcast and via WINS
  -R   (Reload)         Purges and reloads the remote cache name table
  -S   (Sessions)       Lists sessions table with the destination IP addresses
  -s   (sessions)       Lists sessions table converting destination IP
                        addresses to computer NETBIOS names.
  -RR  (ReleaseRefresh) Sends Name Release packets to WINS and then, starts Refresh

  RemoteName   Remote host machine name.
  IP address   Dotted decimal representation of the IP address.
  interval     Redisplays selected statistics, pausing interval seconds
               between each display. Press Ctrl+C to stop redisplaying
               statistics.
```

## arp -a
```
PS C:\Users\Praveen S\OneDrive\networking cmds>     arp -a

Interface: 169.254.92.62 --- 0x10
  Internet Address      Physical Address      Type
  169.254.0.226         88-d8-2e-da-08-c7     dynamic   
  169.254.1.155         0c-dd-24-5d-63-26     dynamic   
  169.254.8.16          88-d8-2e-da-05-48     dynamic   
  169.254.12.8          fc-6d-77-6c-01-1f     dynamic   
  169.254.13.80         3c-ef-a5-a6-10-63     dynamic   
  169.254.19.108        ac-45-ef-06-e3-a7     dynamic   
  169.254.23.183        c8-5e-a9-9e-ac-9b     dynamic   
  169.254.24.84         98-bd-80-dd-b3-8c     dynamic   
  169.254.24.179        88-d8-2e-da-0e-1c     dynamic   
  169.254.25.150        e0-2e-0b-29-c9-a3     dynamic   
  169.254.25.186        68-34-21-7f-00-94     dynamic   
  169.254.29.135        28-95-29-61-d5-32     dynamic   
  169.254.34.227        c8-5e-a9-9e-a0-11     dynamic   
  169.254.36.118        88-d8-2e-da-1a-ce     dynamic   
  169.254.36.228        68-34-21-81-4c-5a     dynamic   
  169.254.40.50         d4-f3-2d-c7-13-e8     dynamic   
  169.254.40.216        98-bd-80-dc-fc-c6     dynamic   
  169.254.42.193        20-0b-74-95-fe-36     dynamic   
  169.254.44.46         b8-f7-75-af-da-66     dynamic   
  169.254.52.73         b8-f7-75-af-a0-0a     dynamic   
  169.254.56.220        ac-50-de-1d-bf-0f     dynamic   
  169.254.57.108        70-1a-b8-a6-79-f3     dynamic   
  169.254.57.137        b8-f7-75-b2-aa-d9     dynamic   
  169.254.57.193        98-bd-80-dd-50-c2     dynamic   
  169.254.63.165        fc-6d-77-6b-e4-87     dynamic   
  169.254.67.34         28-95-29-61-d5-2d     dynamic   
  169.254.69.234        c0-a8-10-8a-24-6a     dynamic   
  169.254.71.184        88-d8-2e-da-00-75     dynamic   
  169.254.72.187        d4-f3-2d-40-4d-f4     dynamic   
  169.254.73.211        fc-6d-77-6f-b7-d3     dynamic   
  169.254.74.198        fc-6d-77-89-96-9e     dynamic   
  169.254.76.124        e0-3a-aa-98-39-47     dynamic   
  169.254.76.166        c8-5e-a9-97-a1-76     dynamic   
  169.254.78.121        fc-6d-77-6b-f2-79     dynamic   
  169.254.81.210        68-34-21-86-01-eb     dynamic   
  169.254.82.9          04-33-c2-1d-59-c5     dynamic   
  169.254.83.63         00-d4-9e-bd-c2-75     dynamic   
  169.254.85.81         88-d8-2e-da-0a-98     dynamic   
  169.254.87.91         b8-f7-75-b7-5a-25     dynamic   
  169.254.91.33         e0-2e-0b-34-31-68     dynamic   
  169.254.93.169        32-83-35-19-a3-98     dynamic   
  169.254.96.66         c0-35-32-7b-34-2d     dynamic   
  169.254.96.74         d8-80-83-c7-99-4f     dynamic   
  169.254.97.131        68-34-21-7f-09-18     dynamic   
  169.254.98.138        c2-f1-1f-87-0d-d1     dynamic   
  169.254.98.172        d4-f3-2d-c7-14-60     dynamic   
  169.254.98.200        88-d8-2e-da-06-10     dynamic   
  169.254.100.185       b8-f7-75-b2-b1-cd     dynamic   
  169.254.107.234       24-b2-b9-c6-c8-75     dynamic   
  169.254.110.17        88-d8-2e-d9-ff-58     dynamic   
  169.254.113.124       28-95-29-61-9d-24     dynamic   
  169.254.121.171       3a-5d-ec-89-57-cc     dynamic   
  169.254.121.181       fc-6d-77-6b-e4-82     dynamic   
  169.254.121.242       68-34-21-81-4c-69     dynamic   
  169.254.122.252       fc-6d-77-8b-98-b3     dynamic   
  169.254.129.97        fc-6d-77-8b-b7-9e     dynamic   
  169.254.134.199       20-58-43-1b-d0-38     dynamic   
  169.254.138.112       08-f9-7e-3a-e3-af     dynamic   
  169.254.138.199       b8-f7-75-b0-2f-cf     dynamic   
  169.254.142.119       b8-f7-75-b3-37-bf     dynamic   
  169.254.151.131       fc-6d-77-6f-b8-05     dynamic   
  169.254.152.123       88-d8-2e-da-0b-8d     dynamic   
  169.254.152.180       14-ac-60-53-14-35     dynamic   
  169.254.154.39        58-e4-eb-5d-dd-06     dynamic   
  169.254.158.100       68-34-21-98-34-88     dynamic   
  169.254.161.9         fc-6d-77-9d-25-a1     dynamic   
  169.254.167.130       b8-f7-75-b2-aa-70     dynamic   
  169.254.168.31        60-dd-8e-cb-4e-9f     dynamic   
  169.254.174.195       ce-cb-ee-cf-49-3d     dynamic   
  169.254.175.232       f8-e4-e3-41-0f-c3     dynamic   
  169.254.176.92        ac-45-ef-06-a4-91     dynamic   
  169.254.176.110       68-34-21-7f-19-35     dynamic   
  169.254.176.162       68-34-21-83-99-f6     dynamic   
  169.254.176.240       e0-2e-0b-36-93-13     dynamic   
  169.254.178.233       dc-97-ba-e7-23-fe     dynamic   
  169.254.180.31        d4-f3-2d-c2-81-ac     dynamic   
  169.254.180.118       dc-21-5c-3a-95-b2     dynamic   
  169.254.185.70        c0-a8-10-8e-02-1a     dynamic   
  169.254.191.7         28-cd-c4-0b-19-e1     dynamic   
  169.254.194.181       d4-f3-2d-c6-e7-5b     dynamic   
  169.254.195.36        68-34-21-7f-00-8f     dynamic   
  169.254.200.237       90-e8-68-b8-0a-71     dynamic   
  169.254.201.187       98-bd-80-db-a2-2c     dynamic   
  169.254.203.128       fc-6d-77-8a-9b-4d     dynamic   
  169.254.203.184       88-d8-2e-d9-ff-e4     dynamic   
  169.254.205.242       28-95-29-61-ff-d5     dynamic   
  169.254.209.70        e0-2e-0b-37-a4-c4     dynamic   
  169.254.218.141       d4-f3-2d-c2-82-29     dynamic   
  169.254.221.42        b8-f7-75-af-95-51     dynamic   
  169.254.226.46        80-13-16-73-c7-33     dynamic   
  169.254.230.93        b8-f7-75-af-bb-6c     dynamic   
  169.254.232.12        e0-2e-0b-3b-21-5d     dynamic   
  169.254.235.212       68-34-21-93-cb-ff     dynamic   
  169.254.240.145       68-34-21-94-07-41     dynamic   
  169.254.242.56        e0-2e-0b-7c-c0-a9     dynamic   
  169.254.244.85        f8-89-d2-ed-be-61     dynamic   
  169.254.245.140       ac-12-03-4f-4f-e8     dynamic   
  169.254.246.171       e0-2e-0b-7c-d9-4a     dynamic   
  169.254.247.184       b8-f7-75-b2-ab-15     dynamic   
  169.254.250.35        88-d8-2e-da-01-c9     dynamic   
  169.254.251.137       68-34-21-7f-19-d5     dynamic   
  224.0.0.2             01-00-5e-00-00-02     static    
  224.0.0.22            01-00-5e-00-00-16     static    
  224.0.0.251           01-00-5e-00-00-fb     static    
  224.0.0.252           01-00-5e-00-00-fc     static    
  239.255.255.250       01-00-5e-7f-ff-fa     static    
  255.255.255.255       ff-ff-ff-ff-ff-ff     static    

Interface: 172.30.224.1 --- 0x29
  Internet Address      Physical Address      Type
  172.30.232.102        00-15-5d-58-40-1b     dynamic   
  172.30.239.255        ff-ff-ff-ff-ff-ff     static    
  224.0.0.2             01-00-5e-00-00-02     static    
  224.0.0.22            01-00-5e-00-00-16     static    
  224.0.0.251           01-00-5e-00-00-fb     static    
  224.0.0.252           01-00-5e-00-00-fc     static    
  230.0.0.1             01-00-5e-00-00-01     static    
  239.255.255.250       01-00-5e-7f-ff-fa     static    
```
## systeminfo
```
PS C:\Users\Praveen S\OneDrive\networking cmds> systeminfo
                                                                              
Host Name:                     DESKTOP-TN2AUV0
OS Name:                       Microsoft Windows 11 Home Single Language
OS Version:                    10.0.26300 N/A Build 26300
OS Manufacturer:               Microsoft Corporation
OS Configuration:              Standalone Workstation
OS Build Type:                 Multiprocessor Free
Registered Owner:              Praveen S
Registered Organization:       N/A
Product ID:                    00342-42784-50940-AAOEM
Original Install Date:         23-09-2026, 06:23:45
System Boot Time:              30-11-2026, 13:33:19
System Manufacturer:           Acer
System Model:                  TravelMate P215-75-G2-TCO
System Type:                   x64-based PC
Processor(s):                  1 Processor(s) Installed.
                               [01]: Intel64 Family 6 Model 170 Stepping 4 GenuineIntel ~1200 Mhz
BIOS Version:                  INSYDE Corp. V1.05tt01a, 01-09-2025
Windows Directory:             C:\WINDOWS
System Directory:              C:\WINDOWS\system32
Boot Device:                   \Device\HarddiskVolume1
System Locale:                 en-us;English (United States)
Input Locale:                  00004009
Time Zone:                     (UTC+05:30) Chennai, Kolkata, Mumbai, New Delhi
Total Physical Memory:         15,869 MB
Available Physical Memory:     3,568 MB
Virtual Memory: Max Size:      21,245 MB
Virtual Memory: Available:     6,459 MB
Virtual Memory: In Use:        14,786 MB
Page File Location(s):         C:\pagefile.sys
Domain:                        WORKGROUP
Logon Server:                  \\DESKTOP-TN2AUV0
Hotfix(s):                     5 Hotfix(s) Installed.
                               [01]: KB5127694
                               [02]: KB5054156
                               [03]: KB5121794
                               [04]: KB5132061
                               [05]: KB5132688
Network Card(s):               2 NIC(s) Installed.
                               [01]: Realtek PCIe GbE Family Controller
                                     Connection Name: Ethernet
                                     Status:          Media disconnected
                               [02]: Intel(R) Wi-Fi 6E AX211 160MHz
                                     Connection Name: Wi-Fi
                                     DHCP Enabled:    Yes
                                     DHCP Server:     255.255.255.255
                                     IP address(es)
                                     [01]: 169.254.92.62
                                     [02]: fe80::32e1:26e8:a25a:57e
                                     [03]: 2403:8600:c090:53:b027:c2fe:4490:3ed
                                     [04]: 2403:8600:c090:53:e224:92f5:b575:36a3
Virtualization-based security: Status: Running
                               Required Security Properties:
                                     Base Virtualization Support
                               Available Security Properties:
                                     Base Virtualization Support
                                     Secure Boot
                                     DMA Protection
                                     UEFI Code Readonly
                                     SMM Security Mitigations 1.0
                                     Mode Based Execution Control
                                     APIC Virtualization
                               Services Configured:
                                     Hypervisor enforced Code Integrity
                               Services Running:
                                     Hypervisor enforced Code Integrity
                               App Control for Business policy: Enforced
                               App Control for Business user mode policy: Enforced
                               Security Features Enabled:
Hyper-V Requirements:          A hypervisor has been detected. Features required for Hyper-V will not be displayed.
```


## Result
Thus Execution of Network commands Performed 
