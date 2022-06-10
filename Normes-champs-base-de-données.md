## Champ email
Suite à des recherches concernant des normes sur un e-mail, il est dis dans la norme [RFC 2281 - SMTP](https://www.ietf.org/rfc/rfc2821.txt) qu'un e-mail constituer comme ceci *localPart@domain* peut avoir maximum 320 caractères ce qui justifie notre choix sur la taille du champ e-mail dans notre base de donnée.

 - localPart -> 64 caractères
 - @ -> 1 caractère
 - domain -> 254 caractères

Source: [The Bit Bucket](https://blog.greglow.com/2019/05/17/sql-column-length-storing-email-addresses-sqlserver-database/)

## Champ password
Suite à vérification de la fonction ***password_hash*** sur la documentation de php, nous avons pu vérifié qu'elle était la taille recommandée pour un mot de passe hashé grâce à l'algorithme ***PASSWORD_DEFAULT***. La taille recommandée est de 255.

Source:
[Documentation ***password_hash*** - PHP](https://www.php.net/manual/en/function.password-hash.php)