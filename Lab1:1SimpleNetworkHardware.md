## Consoling into the router

Connect the router to the computer after powering it on. To access the router:
 - Open Device Manager, check the ports section to see what COM port it is using

On Putty:
 - Serial Line to Connect: COM port from earlier
 - Bits per sec: 9600
 - Data buts: 8
 - Parity: none
 - Stop bits: 1
 - Flow control: none

Under session: Select Serial and change the COM port to the # from earlier

Set up the subnets for each computer (reference: https://senaakbulut.medium.com/ip-subnetting-in-cisco-packet-tracer-a1322d721369)
 - Default Gateway was set to 192.168.3.1

Router setup for FastEthernet0/1:

<img width="479" alt="Screenshot 2024-08-26 at 3 29 56 PM" src="https://github.com/user-attachments/assets/aba5761c-e94f-43f2-b783-237248f68b83">

Same was done for 0/0, both configurations can be seen below

<img width="343" alt="Screenshot 2024-08-26 at 3 30 15 PM" src="https://github.com/user-attachments/assets/cb00aa2e-03be-49fe-91b5-54630625c1df">


Set up the IP addresses for each device
 - Use Advanced Network config on the Kali to set up the end devices... (192.168.3.15 for Foster, 192.168.1.15 for Skiff)

Ping from Foster to Default Gateway and Foster to Skiff

<img width="462" alt="Screenshot 2024-08-26 at 3 33 36 PM" src="https://github.com/user-attachments/assets/c16575aa-8b15-48f0-8e0f-5d600a5f3ab3">

