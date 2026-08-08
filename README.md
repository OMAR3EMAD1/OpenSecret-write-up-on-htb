# OpenSecret-write-up-on-htb
this is my write up in OpenSecret challenge in hack the box academy



first let me login in chall 
<img width="845" height="592" alt="image" src="https://github.com/user-attachments/assets/acd0cedd-592c-4be9-88fd-a4d5cedf991d" />

Iam added the  credintials and this message is appear >>> (No session token provided)
let me think about the session mechanistm because he write thing about jwt in description
 >>> I open source code by press f12 and i show the problem
>>> <img width="1149" height="597" alt="image" src="https://github.com/user-attachments/assets/99acd649-92f0-46c1-b2df-7451a4bbf9f0" />

the secret key use in generate jwt token is public !! 
(client-side JavaScript.)
i copy the flag and submit it 

<img width="387" height="159" alt="image" src="https://github.com/user-attachments/assets/19dc618e-e489-40b1-861c-9943ae7eb765" />

clallenge solved .....
