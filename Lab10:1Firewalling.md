## Firewalling activity

Start by denying the network 192.168.11.0 access to the network connected to router 3, as close to that network as possible (outbound interface)
 - Just using a simple blanket standard rule

![image](https://github.com/user-attachments/assets/e4d5c77a-7819-4830-94dd-32c5e525e70d)

Ping test

![image](https://github.com/user-attachments/assets/6d4db558-06fa-4233-b22e-54cbca0a2ac1)

Then deny network 192.168.10.0/24 access to the ISP (I think the actual address was 200.200.200.2, I would have changed this later)
 - This uses an extended rule for more detailed permit/deny actions

![image](https://github.com/user-attachments/assets/08c1faa4-863f-4760-9642-d50703f32252)

Ping test

![image](https://github.com/user-attachments/assets/5099ef2e-5bf1-44e8-add4-b88e0f61236f)

Next is my attempt at the rules for the optional objectives. As you can see, the Deny2Fileserver one works, but I could not get either of the service related ones to work properly, as they aren't detecting any matches (and yes, I tested this, and it did not work as anticipated)

> I do understand that there is a blanket deny any at the bottom of these rules, but it didn't seem to be activating. Which is why there is an extra deny there. I feel like this should work, but it doesn't, and I don't know what else to try, so that's all I have.

![image](https://github.com/user-attachments/assets/5d4d7d95-594d-438b-a07a-f71fde50bcbf)

Deleting an Access List

![image](https://github.com/user-attachments/assets/72672c93-d2ad-41a9-8223-bdf9d904bd61)
