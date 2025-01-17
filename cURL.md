# cURL (
cURL est un outil de ligne de commande utilisé pour transférer des données entre des serveurs et des clients 

Site officiel : [https://github.com/curl/curl](https://github.com/curl/curl)




## Commandes



#### HTTP : obtain protocol headers from server
`curl –-head http://www.google.fr`

#### HTTP : download a file  
`curl –o myfile.xxx http://site.org/file.xxx`

#### HTTP : Authentication + download  
`curl http://artafak:Passw0rd@sub.site.org/file.xxx`

#### HTTP : Separate the sending of a header and a GET message
`curl –l http://www.site.org/ --next www.site.org/` (_example:_ `curl -d user=artafak http://www.site.org/post.cgi --next http://www.site.org/page.html`)   

### SSH : Authentication with key  
`curl –u "artafak:pa$$word" --key ~/.ssh/id_rsa --pubkey ~/.ssh/id_rsa.pub scp://sub.site.org`

#### FTP : Authentication + download 
`curl ftp://artafak:pa$$word@ftp.site.org:21/file.xxx`

#### FTP : Authentication + upload 
`curl –u artafak:FTPPa$$word –T file.xxx ftp://ftp.site.org/`

#### FTP + SSL : Authentication + download   
`curl --ftp-ssl –u artafak:pa$$word ftp://site.org:21/fichier.xxx`

#### SMTP: Send mail 
`curl --mail-from bob@othersite.org --mail-rcpt alice@site.org smtp://srv-mail.site.org`  


## Specific arguments  
   
`-v` : verbose mode   
`curl --limit-rate 5MB –O http://sub.site.org/fichier.xxx` : Limit download rate (_example:_ 5 MB/s)  [**--limit-rate**]   
`curl –z <JJ-MMM-AA> http://sub.site.org/fichier.xxx` : download files only if they have been modified before a past date [_similar_ **-z**]   
`--upload-file` : Upload mode (_similar_ `-u`)  
`--trace` : trace all queries  
`--trace-ascii` : record all queries in txt file (`curl --trace-ascii myfile.txt  http://www.google.fr`)  
`--trace-time` : record all queries with exchange time   
`-x` : Configure a proxy (_example:_ `curl –x proxy.mydmn.org:3128 http://www.mydmn.org/`)  [think about unset current proxy configuration before with  `unset http_proxy` and `unset https_proxy` commands]
`--cookie` : send the content of a cookie to the webserver (example: `curl --cookie "name=artafak" http://www.site.org`)  
it's possible to specify an existing cookie file: `curl --cookie Mycookie.txt http://www.site.org`   
`--dump-header` : record only HTTP headers (example: `curl --dump-header Fileheaders.txt http://www.site.org`)   