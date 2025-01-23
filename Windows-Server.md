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

**Étape 1 :** mettre à jour les contrôleurs de domaine et les ordinateurs clients  
Il s'agit simplement d'une étape de maintenance qui permet au processus de renommage de se dérouler un peu plus facilement.   

**Étape 2 :** Créer une nouvelle zone DNS  
Créez une nouvelle zone de recherche directe pour le domaine à déplacer dans le DNS. Une fois le changement de nom effectué, les ordinateurs seront automatiquement déplacés vers la nouvelle zone.  

**Étape 3 :** Exécuter rendom /list  
Sur un DC, exécutez une invite de commande avec privilèges élevés et la commande `rendom /list`. Cela créera un fichier xml appelé « **Domainlist.xml** » dans le dossier des utilisateurs administrateurs.  

**Étape 4 :** Créer un nouveau domaine  
Modifiez le fichier **Domainlist.xml**, à savoir tous les champs DNSname et NetBiosName renseignés. **Ne modifiez PAS les champs GUID**. Enregistrez vos modifications.  

**Étape 5 :** Rendom /showforest  
Exécutez la commande `rendom /showforest` pour vous assurer que le nouveau nom de domaine est prêt à être déployé.  

**Étape 6 :** Rendom /upload  
Exécutez la commande `rendom /upload` pour créer les instructions de renommage et pour renseigner les instructions sur chaque contrôleur de domaine de la forêt. Attendez que chaque contrôleur de domaine ait répondu.  

**Étape 7 :** Rendom /prepare  
Une fois que tous les contrôleurs de domaine ont répondu à la commande **/upload**, exécutez la commande `rendom /prepare` et attendez que tous les contrôleurs de domaine répondent. Cette commande gèle la structure de la forêt en préparation du processus de changement de nom.  

**Étape 8 :** Rendom /execute  
Lorsque tous les contrôleurs de domaine ont répondu à la commande **/prepare**, exécutez la commande `rendom /execute` pour lancer le processus de changement de nom. Les contrôleurs de domaine redémarrent et mettent à jour leurs noms NetBIOS et de forêt.  

**Étape 9 :** redémarrez les ordinateurs clients.  
Redémarrez et connectez-vous à tous les ordinateurs clients pour les déplacer vers le domaine nouvellement renommé, en sélectionnant « _Autre utilisateur_ » sur les machines Win 10 ou « _Changer d’utilisateur_ » sur Win 7.  

**Étape 10 :** Supprimez l’ancienne zone DNS.  
Supprimez l'ancienne zone DNS pour forcer les imprimantes et autres périphériques à se déplacer vers la nouvelle zone DNS.  

**Étape 11 :** Rendom /end  
Une fois que tous les ordinateurs clients et imprimantes ont été déplacés vers le domaine nouvellement renommé, sur un contrôleur de domaine, exécutez la commande `rendom /end` dans une invite de commande avec privilèges élevés. Si des ordinateurs clients ne se trouvent pas dans le nouveau domaine, ils devront être joints manuellement.  

**Étape 12 :** Rendom /clean  
La commande `rendom /clean` prépare tous les contrôleurs de domaine à être renommés à nouveau.  

**Étape 13 :** (_Facultatif_) Suffixes DNS principaux des serveurs  
Si le suffixe DNS principal d'un serveur, DC ou non DC, n'a pas changé, accédez aux propriétés système, sous l'onglet **Nom de l'ordinateur**, cliquez sur « modifier », puis sur « plus », et vous pourrez alors modifier le suffixe DNS pour qu'il corresponde au nouveau domaine.  

[Source](https://community.spiceworks.com/t/how-to-use-the-rendom-utility-to-change-a-domain-name/1011484)

