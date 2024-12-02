I downloaded each of the VMs, fired up the centos ones, and gave them IP addresses. they were able to ping between each other so I made almost identical pages on them, with the number being different on the respective server

![{168B4A87-9091-45EA-893C-9B49A0B5FA2A}](https://github.com/user-attachments/assets/a7042511-719f-49ab-bd7f-b853a38b99b1)

![{88E8A4AC-C9B5-4239-9F75-58FBD3988AD1}](https://github.com/user-attachments/assets/35371316-cf70-4f90-895e-ccc725d2aea0)

I then started the httpd service on both of them with `sudo systemctl start httpd`

For the haproxy server, I started it, ran `dhclient` to get it an ip address, pinged the other servers, and then edited the /etc/haproxy/haproxy.cfg file to say the following:

![{ED22445F-4215-4B70-9E6F-CDD85F36BF96}](https://github.com/user-attachments/assets/59b1a36d-c047-41be-8d2d-99551f0ff733)

