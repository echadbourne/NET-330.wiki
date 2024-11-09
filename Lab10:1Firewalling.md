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

Next is the Deny2Fileserver and Web2Webserver rules. Basically I just specified the one protocol I wanted to get through for the web server, and denied the file server access to the ISP

> I do understand that there is a blanket deny any at the bottom of these rules, but I had some trouble with that so I added more. Turns out the issue wasn't related, so it was unnecessary.

![image](https://github.com/user-attachments/assets/5602302e-c640-4f64-a0c0-16f3dfdd4517)

> Side note, I don't like how cisco packet tracer shows the interface connections in the overall topology. I was applying rules to the wrong interface. And apparently you can only have one access list active at a time.

Deleting an Access List

![image](https://github.com/user-attachments/assets/72672c93-d2ad-41a9-8223-bdf9d904bd61)
