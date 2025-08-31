1) Create listener with port 1721 via netmgr?
ANS:
set the environment and startup the database
<img width="1230" height="691" alt="image" src="https://github.com/user-attachments/assets/5c920abf-77b7-4ac6-a8c4-edad2e0704d4" />
System configuration checking
<img width="1177" height="607" alt="image" src="https://github.com/user-attachments/assets/7afe0b3f-2265-4af2-86bd-eb3cf55654fd" />
by using netmgr tool set the listner
<img width="761" height="617" alt="image" src="https://github.com/user-attachments/assets/4787ed3e-fe53-43ff-8dc6-a7f9f243d0b2" />
<img width="765" height="641" alt="image" src="https://github.com/user-attachments/assets/9f082c9b-bdda-49cf-95d3-e895044d1155" />
<img width="763" height="633" alt="image" src="https://github.com/user-attachments/assets/820881f4-44ba-48ae-bc66-80fc87ff785c" />
After this, we need to select- Database Services
To set, 
Global Database Name: prod
SID: prod
Then goito File save and exit.

2. Create TNSnames file with manual method?
<img width="872" height="133" alt="image" src="https://github.com/user-attachments/assets/5a605475-68dc-430b-bf3f-5482a646d158" />

After creating and editing, file tnsnames.ora is created
<img width="770" height="157" alt="image" src="https://github.com/user-attachments/assets/55b5c303-753f-4d16-bd76-e4761444e0fa" />
In vi tnsnames.ora created with  tns name as “sha”.
<img width="873" height="443" alt="image" src="https://github.com/user-attachments/assets/4f763ec5-fe34-4a65-8768-62e6921d6f16" />

To verify this, we need to ping this tns with “sha” name.
<img width="1897" height="327" alt="image" src="https://github.com/user-attachments/assets/effa1023-3240-4e25-8309-0addc679aff7" />

3) Perform DB connectivity using service name
<img width="1897" height="327" alt="image" src="https://github.com/user-attachments/assets/af9e6737-b47a-41cc-9327-26736d5421ad" />

sql> Lsnrctl start listener

<img width="651" height="221" alt="image" src="https://github.com/user-attachments/assets/6cf4af76-a0ea-4376-99b3-924d3eee9ed5" />

4) List out some ORA error if user is not able to do connectivity using service name due to listener issues?
 
a) ORA-12170: TNS:Connect timeout occurred
Reason: Network issue, firewall block, or wrong host/port.
b) ORA-12514: TNS:listener does not currently know of service requested in connect descriptor
c) ORA-12560: TNS:protocol adapter error

5) How to stop, start the Listener process?

<img width="1072" height="701" alt="image" src="https://github.com/user-attachments/assets/6a4649aa-bad2-4ce0-9dd3-9c1fd8274f42" />
<img width="1038" height="570" alt="image" src="https://github.com/user-attachments/assets/4036c40c-daba-46e4-a198-3d04a4bbfb49" />

6) How to check status of listener?

<img width="1087" height="533" alt="image" src="https://github.com/user-attachments/assets/83f97279-d701-4e0c-b47a-1a38877048de" />

7) What command you will use to reload listener?

<img width="748" height="177" alt="image" src="https://github.com/user-attachments/assets/fa962b20-6a26-4360-9f5b-b13f96d9bf6c" />

8) How to check listener status from OS prompt?

<img width="772" height="60" alt="image" src="https://github.com/user-attachments/assets/1a54c2e5-e6dd-4c53-ae11-7d9b72dd7cca" />

9) How to kill listener process (PID) from OS prompt?

<img width="752" height="88" alt="image" src="https://github.com/user-attachments/assets/189b9c04-8e71-4fed-83b3-8e8213e68711" />

10) How to check listener logs?

