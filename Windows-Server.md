# Récupérer des ISO de Microsoft(r) Windows(r) Server en ligne :  
- Sur Archive.org :  [CDROM Images](https://archive.org/details/cdromimages), [Operating System Softwares](https://archive.org/details/operatingsystemsoftware), [Operating System CDs](https://archive.org/details/operatingsystemcds)
- [LeCrabe.info section téléchargements](https://lecrabeinfo.net/telecharger/cat/systemes-dexploitation/windows-server)
- [BitsParadise (forum)](https://bitsparadise.info/index.php/forum/topic/microsoft-windows-server-2016-standard-x64-fr-iso/)

# Renommer un domaine Active Directory

**Précautions à prendre :**      
- Sauvegarder les données : sauvegardez, sauvegardez et sauvegardez !   
- Vérification de la santé de l’infrastructure : utiliser les outils `dcdiag /v` et RepAdmin pour s'assurer de l'état de santé du domaine      
- Disponibilité des ressources : vérifier l'espace disque disponible, la mémoire ...     
- Configurer les enregistrements DNS : s'assurer que tous les enregistrements DNS sont correctement configurés pour le nouveau nom de domaine. Vous devrez mettre à jour les enregistrements DNS sur vos serveurs DNS et clients.     
- Mettre à jour les certificats SSL : Si vous utilisez des certificats SSL, vous devrez les mettre à jour pour refléter le nouveau nom de domaine.    

**Renommage du domaine :**   
- Sur le serveur principal, exécutez l’assistant de renommage à l’aide de la commande `rendom /prepare`  
- Exécutez ensuite à nouveau l’assistant de renommage à l’aide de la commande `rendom /execute`  
- redémarrez   

**Après le renommage :** 

- Vérifier la santé de l’infrastructure : Utilisez à nouveau les outils DCDiag et RepAdmin pour vérifier l’état de votre infrastructure.   
- Mettre à jour les paramètres clients : Mettez à jour les paramètres clients pour refléter le nouveau nom de domaine. Cela peut nécessiter des modifications sur les ordinateurs clients, les serveurs, les appareils réseau, etc.   
- Effectuer des tests approfondis : sites Web internes, applications tierces, ...      



