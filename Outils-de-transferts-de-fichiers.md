# SCP (Secure CoPy)
La commande scp permet de transférer de façon sécurisée (à travers SSH) des fichiers vers (ou depuis) une machine distante  
_NB : Nécessite que SSH soit activé sur la machine distante_  
 
**Transfert vers une machine distante**  
format : _scp fichier.xyz utilisateur@ip_machine_distante:/chemin/de/destination/fichier.xyz_  
`scp file1 user@192.168.1.10:~/var/www/file1copied`

**Transfert depuis une machine distante**  
format : _scp utilisateur@ip_machine_distante:/emplacement/distant/du/fichier.xyz /emplacement/local/pourle/fichier.xyz_  
`scp user@192.168.1.10:/var/fichier.xyz .`  
_le "**.**" indiquera de copier le fichier dans le dossier actuel_ 



# cURL
cURL est un outil de ligne de commande utilisé pour transférer des données entre des serveurs et des clients 
Site officiel : [https://github.com/curl/curl](https://github.com/curl/curl)


### Commands

**HTTP/s: file download**
`curl -O https://example.org/malfile.exe`

**HTTP/s: file upload**
`curl -F 'file=@/path/to/malfile.exe' https://example.org/upload`

**HTTP/s: obtain protocol headers from server**
`curl –-head http://www.example.fr`

**HTTP/s: download a file**
`curl –o myfile.xxx http://example.org/file.xxx`

**HTTP/s: Follow redirects**
`curl -L http://example.com`    

**HTTP/s: ignore SSL errors**
`curl -k https://example.com` -> **-k** flag to ignore SSL errors

**HTTP/s: Authentication + download**
`curl http://admin:Passw0rd@sub.example.org/file.xxx`

**HTTP/s: Separate the sending of a header and a GET message**
`curl –l http://www.site.org/ --next www.example.org/` (_example:_ `curl -d user=admin http://www.example.org/post.cgi --next http://www.site.org/page.html`)   

**HTTP/s: send a GET request (used to retrieve data from a server)**
`curl -X GET https://example.com`  

**HTTP/s: send a POST request (used to submit data to a server)**
`curl -X POST -d "username=admin&password=password" https://example.com/login`   

**HTTP/s: send a PUT request (used to update data on a server)**
`curl -X PUT -d "new_password=12345" https://example.com/users/1`   
_This will send a PUT request to the example.com server and update the password of the user with ID 1._     

**HTTP/s: send a DELETE request (used to delete data on a server)**
`curl -X DELETE https://example.com/users/1`  
_This will send a DELETE request to the example.com server and delete the user with ID 1._   

**HTTP/s: send a custom HTTP headers**
`curl -H "Authorization: Bearer token" https://example.com/api`  
_This will set the Authorization header to “Bearer token” for the API request._    

**HTTP/s: Send a custom User-Agent**
`curl -A "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/58.0.3029.110 Safari/537.3" https://example.com` 

**HTTP/s: Password spraying**
`curl -u '<username>:<password>' http://example.com/`   

**HTTP/s: Testing API endpoints**
`curl -X GET -H 'Authorization: Bearer token' https://example.com/api`   

**HTTP/s: Get the status code as response**
`curl -I -s -o /dev/null -w "%{http_code}" https://example.com/`   

**HTTP/s: Only get the headers as a response**
`curl -v -I  https://example.com/`  

**Get information about an IP**
`curl  ipinfo.io/<ip>`   



**SSH : Authentication with key**
`curl –u "admin:pa$$word" --key ~/.ssh/id_rsa --pubkey ~/.ssh/id_rsa.pub scp://sub.example.org`



**FTP : Authentication + download**
`curl ftp://admin:pa$$word@ftp.example.org:21/file.xxx`

**FTP : Authentication + upload**
`curl –u admin:FTPPa$$word –T file.xxx ftp://ftp.example.org/`

**FTP + SSL : Authentication + download**
`curl --ftp-ssl –u admin:pa$$word ftp://example.org:21/fichier.xxx`

**SMTP: Send mail**
`curl --mail-from bob@othersite.org --mail-rcpt alice@site.org smtp://srv-mail.example.org` 


### Specific arguments  
   
`-v` : verbose/debug mode  
`-C`: resume download (_example:_`curl -C - -O https://example.com/large_file.iso`)   
`curl --limit-rate 5MB –O http://sub.example.org/fichier.xxx` : Limit download rate (_example:_ 5 MB/s)  [**--limit-rate**]   
`curl –z <JJ-MMM-AA> http://sub.example.org/fichier.xxx` : download files only if they have been modified before a past date [_similar_ **-z**]   
`--upload-file` : Upload mode (_similar_ `-u`)  
`--trace` : trace all queries  
`--trace-ascii` : record all queries in txt file (`curl --trace-ascii myfile.txt  http://www.example.org`)  
`--trace-time` : record all queries with exchange time   
`-x` : Configure a proxy (_example:_ `curl –x proxy.srv-proxy.org:3128 http://www.example.org/`)  
[think about unset current proxy configuration before with  `unset http_proxy` and `unset https_proxy` commands]   

`--cookie` : feed the webserver with a homemade cookie, _for examples:_   
`curl --cookie "name=admin" http://www.example.org`)   
`curl --cookie "user=admin; session=12345" https://example.com`   
`curl -b cookies.txt http://example.com/profile` -> **-b** flag is used to specify the file containing the cookies      

`--dump-header` : record only HTTP headers (example: `curl --dump-header Fileheaders.txt http://www.site.org`)     