# cURL (
cURL est un outil de ligne de commande utilisé pour transférer des données entre des serveurs et des clients 

Site officiel : [https://github.com/curl/curl](https://github.com/curl/curl)

## Commandes







### S'authentifier avec une clé SSH 
`curl –u "playerone:pa$$word" --key ~/.ssh/id_rsa --pubkey ~/.ssh/id_rsa.pub scp://mysite.mydomaine.org`

#### FTP : Authentification + téléchargement 
`curl ftp://playerone:pa$$word@ftp.mysite.org:21/file01`

#### FTP + SSL : Authentification + téléchargement  
`curl --ftp-ssl –u phil:Passw0rd ftp://mydmn.org:21/file01`
