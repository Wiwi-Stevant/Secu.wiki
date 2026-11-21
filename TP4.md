# TP4 · Sécurité web : quand une donnée devient une instruction
## Mission 1 : 
pour me connecter au compte administateur sans utiliser de mot de passe, j'ai utiliser une injection sql. pour me faciliter la vie, je suis passer par Burp pour pouvoir envoyer plus facilement des nouvelles tentatives. j'ai fini par faire trouver l'email de l'admin sur le site et est tenté : `admin@juice-sh.op' or 1 == 1 --` mais la partie (`or 1== 1`) ne sert a rien vu que j'ai deja un email valide. ensuite, le `' --` sert a ne pas faire attention au reste de la requete sql et donc bypass le mot de passe.  
Donc la requete exacte était `admin@juice-sh.op' --`  
<img width="10797" height="807" alt="Capture d&#39;écran 2026-11-20 152546" src="https://github.com/user-attachments/assets/8caeec00-371b-4995-ba85-529ad5af1cc7" />

## Mission 2 : 
<img width="1263" height="632" alt="image" src="https://github.com/user-attachments/assets/0ba6be50-4766-491a-86a6-4b73a6398bec" />

<img width="1567" height="680" alt="image" src="https://github.com/user-attachments/assets/e2ec245e-baf4-46b7-a002-70e2332ab149" />

## Mission 3 : 
tout d'abord, j'ai chercher un endroit ou du texte que j'écris, s'affiche sur la page. la barre de recherche correspond a ce que je cherche, quand quelque chose n'est pas trouver, il affiche ne nom de ce qu'on a écrit.  
j'ai donc taper une injection XSS dans la barre de recherche (`<iframe src="javascript:alert('xss')">`) et l'ors de l'execution, j'ai bien recu l'alerte.  
<img width="1331" height="553" alt="image" src="https://github.com/user-attachments/assets/8654cb83-0b48-4b7b-911b-7029188486fb" />  

pour integrer une faille XSS directement dans mon compte, je me suis rendu sur Burp. je ai remplis le form pour la creation de mon compte avec une email valide et l'ai intercepter avec burp. une fois intercepté, je l'ai modifier dans le repeter et ai changer le mail par la faille (`"<iframe src=\"javascript:alert('xss')\"></iframe>"`).  
quand l'admin ouvre son pannel d'administration, la fausse email de mon compte s'affiche et le code s'execute.
<img width="1417" height="377" alt="Capture d&#39;écran 2026-11-21 132708" src="https://github.com/user-attachments/assets/3b952208-c796-46e9-bbaa-39041844037c" />

<img width="1401" height="832" alt="image" src="https://github.com/user-attachments/assets/257746f2-4cc7-47bc-8496-4d49b43ca9f7" />
