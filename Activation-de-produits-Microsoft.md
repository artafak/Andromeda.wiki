

### Activer les produits Microsoft   

Activer Windows avec PowerShell  
Cette méthode montre comment activer Windows à l'aide de PowerShell en mode administrateur.  

Étapes pour activer Windows :  
Ouvrir PowerShell en tant qu'administrateur :  

Appuyez sur Win + S, tapez « PowerShell », puis cliquez avec le bouton droit sur **Windows PowerShell** et sélectionnez **Exécuter en tant qu'administrateur** .  
Exécutez la commande suivante :  

```
irm https://get.activated.win | iex​
```

`irm` est l'abréviation de `Invoke-RestMethod`, qui récupère le script à partir de l'URL donnée.  
`iex` est l'abréviation de `Invoke-Expression`, qui exécute le script récupéré.  
Appuyez sur la touche [1] de votre clavier pour sélectionner l'**activation HWID** (activation permanente de Windows).  

Suivez les instructions à l'écran et attendez la fin du processus.  

Redémarrez votre PC après l'activation pour appliquer les modifications.  


------

Remarques :
Assurez-vous de disposer d'une connexion internet stable lors de l'exécution de la commande.  
Cette méthode nécessite des privilèges d'administrateur pour fonctionner.  
Vérifiez toujours la source des scripts avant de les exécuter afin de vous assurer qu'ils sont sûrs et fiables.  




Pour une **version antérieure à Windows 8** et/ou non pourvue de PowerShell, télécharger et exécuter en administrateur le fichier de commandes disponible sur le **Github officiel** de MAS : [All-In-One-Version-KL](https://github.com/massgravel/Microsoft-Activation-Scripts/blob/master/MAS/All-In-One-Version-KL/MAS_AIO.cmd)  

![](https://i.postimg.cc/WpyCH7K5/activate.png) 


