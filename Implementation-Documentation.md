# Video_Conference

N.B This is an academic assignment. Implemented using Agora.io API.

Team Members:   
`Soumic Shekhar     - 1712654643   `  
`Jarin Sayma        - 1711234642   `  
`Jabir Ibne Kamal   - 1320177042  (inactive)  `  
`S. M. Ahsanul Hoq  - 1813176042  (inactive)  `  



![image_final](https://user-images.githubusercontent.com/47942049/94367852-e5afd400-0102-11eb-922d-628f5a735c43.png)



## Implemented Features:  
{including registration and log in [UI by Jarin Sayma, Logic by Soumic SHekhar]}  

### Client-Side:  
**UI-**
1. Lobby(one to one)  
2. Add Contacts  
3. Invite Code  
4. Video call //Using agora.io API  

**Logic-**
1. Firebase CRUD //partial
2. HTTP POST request
3. Data Persistence 

### Server-Side(microservice):  
1. Generate User ID  
2. Generate Channel ID //to initiate Video Calls.  
3. Generate Invite  
3. Add User to Database[given(email, password), insert invite]   
4. Add contacts to User Database[given(invite), insert Channel ID]  

### Tests:  
1. Firebase Authentication 
2. Firestore Data Management  
3. HTTP Request //this test is used heavily to validate microservices functions in conjunction with POSTMAN  
4. Widget test  
5. Add multiple users // this test adds multiple users to the database and adds each other to each other contacts

## To be Implemented features:
1. Profile
2. Contact Search
3. File Share (on Process)
4. Chat
5. Notification and alerts (call alert on Process)


## Major Caveat during project development:
'flutter upgrade' and 'firebase function deploy' CLI functions are prone to DNS blocking. According to our findings, these functions get blocked form running alongside Reddit. And the only way to work afterward is to use a VPN. To avoid miss interpretation, their CLI functions were run in both Windows and Linux by me and 2 other friends of mine using both broadband and 4G. A considerable amount of time was spent diagnosing the problem. 