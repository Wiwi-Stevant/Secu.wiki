# Mission 1 : 
pour me connecter au compte administateur sans utiliser de mot de passe, j'ai utiliser une injection sql. pour me faciliter la vie, je suis passer par Burp pour pouvoir envoyer plus facilement des nouvelles tentatives. j'ai fini par faire trouver l'email de l'admin sur le site et est tenté : `admin@juice-sh.op' or 1 == 1 --` mais la partie (`or 1== 1`) ne sert a rien vu que j'ai deja un email valide. ensuite, le `' --` sert a ne pas faire attention au reste de la requete sql et donc bypass le mot de passe.  
Donc la requete exacte était `admin@juice-sh.op' --`  
<img width="10797" height="807" alt="Capture d&#39;écran 2026-11-20 152546" src="https://github.com/user-attachments/assets/8caeec00-371b-4995-ba85-529ad5af1cc7" />

# Mission 2 : 
<img width="1263" height="632" alt="image" src="https://github.com/user-attachments/assets/0ba6be50-4766-491a-86a6-4b73a6398bec" />

<img width="1567" height="680" alt="image" src="https://github.com/user-attachments/assets/e2ec245e-baf4-46b7-a002-70e2332ab149" />

# Mission 3 : 

<img width="1417" height="377" alt="Capture d&#39;écran 2026-11-21 132708" src="https://github.com/user-attachments/assets/3b952208-c796-46e9-bbaa-39041844037c" />

<img width="1401" height="832" alt="image" src="https://github.com/user-attachments/assets/257746f2-4cc7-47bc-8496-4d49b43ca9f7" />
