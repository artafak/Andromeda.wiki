# Windows all-versions   

## Téléchargement d'ISOs   
* Télécharger les ISO depuis [lecrabeinfo.net](https://lecrabeinfo.net/telecharger/)
* Télécharger les [images de Windows 10](https://lecrabeinfo.net/tutoriels/telecharger-iso-windows-10/)
* Télécharger tous les ISO (de Windows XP à Windows 11 + Microsoft Office) sur [massgrave.dev](https://massgrave.dev/genuine-installation-media)
* Télécharger sur [JustGeek.fr](https://www.justgeek.fr/telecharger/)  


## Liens de téléchargement direct  
* [Windows 10 22H2 French x86.iso](https://lecrabeinfo.net/telecharger/windows-10-22h2-x86/)
* [Windows 10 22H2 French x64.iso](https://lecrabeinfo.net/telecharger/windows-10-22h2-x64/)
* [Windows 11 24H2 French x64.iso](https://wid.lecrabeinfo.net/?file=Win11_24H2_French_x64)
* Télécharger [Windows 11 depuis le site de Microsoft](https://www.microsoft.com/fr-fr/software-download/windows11)


## Méthode d'activation sans outils   
Le processus ne prend que quelques secondes. Une fois le script exécuté, le produit Microsoft choisi (Windows ou Office) est activé de manière permanente et sans restrictions.   
Cette technique, connue sous le nom de **Microsoft Activation Script** (MAS), est un projet open source. Le site officiel (https://massgrave.dev/) fournit des instructions claires pour utiliser cet outil. L'avantage de MAS est qu'il fonctionne avec les versions officielles des logiciels, éliminant ainsi les risques associés aux versions piratées.    

* Ouvrir PowerShell en Administrateur 
* exécuter la commande suivante : `irm https://get.activated.win | iex`


Pour une **version antérieure à Windows 8** et/ou non pourvue de PowerShell, télécharger et exécuter en administrateur le fichier de commandes disponible sur le **Github officiel** de MAS : [All-In-One-Version-KL](https://github.com/massgravel/Microsoft-Activation-Scripts/blob/master/MAS/All-In-One-Version-KL/MAS_AIO.cmd)  

![](https://i.postimg.cc/WpyCH7K5/activate.png) 

(Sources : [Commentcamarche.net](https://www.commentcamarche.net/applis-sites/bureautique/31029-technique-secrete-windows-office-gratuits/) et [david-informaticien.com](https://david-informaticien.com/blog/conseils-pratiques/3057-activer-windows-et-microsoft-office-gratuitement-a-vie-la-methode-revolutionnaire))


***


## Préparer une clé usb d'installation Windows  
#### Avec l'outil Microsoft Media Creation Tool  
* Télécharger l'outil [Media Creation Tool](https://go.microsoft.com/fwlink/?linkid=2156295)  

#### Avec Ventoy  
* Télécharger [Ventoy](https://www.ventoy.net/en/download.html)  
/!\ Ventoy ne prend pas en charge le _secure boot_ ni l'UEFI  

#### Avec Rufus   
* Télécharger [Rufus](https://rufus.ie/downloads/)      
* Suivre la procédure [ici](https://www.malekal.com/creer-une-cle-usb-installation-de-windows-11-avec-rufus/)


***

## Windows 11 
### Installer Windows 11 sans connexion réseau   

Une fois sur cet écran   
![](https://www.it-connect.fr/wp-content-itc/uploads/2024/02/Windows-11-Passer-etape-Il-est-temps-de-vous-connecter-a-un-reseau.jpg)

* Appuyez sur les touches "MAJ + F10" (SHIFT + F10)   
* Saisir la commande suivante : `OOBE\BYPASSNRO`
* L'ordinateur va redémarrer...   
* Relancer l'installation (langue, clavier...)   
* Maintenant, un bouton "Je n'ai pas Internet" s'affiche maintenant   

![](https://www.it-connect.fr/wp-content-itc/uploads/2024/02/Windows-11-Je-nai-pas-Internet.jpg)   
(source : [It-connect.fr](https://www.it-connect.fr/comment-installer-windows-11-sans-connexion-a-internet/))



### Restaurer l’ancien menu contextuel dans Windows 11    
* Invite de commande (mode Administrateur)  
* exécuter la commande : `reg.exe add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve`  
* redémarrer   

### Restaurer les menus contextuels modernes dans Windows 11   
* Invite de commande (mode Administrateur)  
* exécuter la commande : `reg.exe delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f`  
* redémarrer   

(Source : [Microsoft](https://answers.microsoft.com/fr-fr/windows/forum/all/restaurer-lancien-menu-contextuel-du-clic-droit/d4e4b042-883d-4b3e-a6d1-6e60d7aed96f))   

***

### Enlever les bloatwares Microsoft/tiers de Windows 11

* Ouvrir PowerShell en Administrateur   
* exécuter la commande suivante : `& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))`   

(source : [Win11Debloat](https://github.com/Raphire/Win11Debloat))   



## Installer une application sans passer par le Microsoft Store   

Il existe le logiciel **AltApp Installer**, projet Opensource disponible sur [Github](https://github.com/mjishnu/alt-app-installer) et permettant d'installer n'importe quel programme du Microsoft Store.   
* [AltApp Installer](https://github.com/mjishnu/alt-app-installer/releases/tag/v2.7.0) (version GUI/graphique)   
* [AltApp Installer](https://github.com/mjishnu/alt-app-installer-cli) (version CLI/Commandline Interface)   


La méthode manuelle, plus complexe, est expliquée en détail sur le site de Lazyadmin.nl [disponible ici](https://lazyadmin.nl/it/install-microsoft-store-apps-without-store/)    

## Assistance rapide
Windows 11 intègre un outil d'assistance rapide, permettant d'inviter une personne à se connecter à votre PC pour vous aider ou proposer votre aide à une autre personne.

Cliquez pour [Installer l'assistance rapide](https://support.microsoft.com/fr-fr/windows/r%C3%A9soudre-les-probl%C3%A8mes-de-pc-%C3%A0-distance-%C3%A0-l-aide-de-assistance-rapide-b077e31a-16f4-2529-1a47-21f6a9040bf3)

Avant de pouvoir l’utiliser, vous devez activer l’accès. 
* Appuyez sur le bouton Démarrer, et tapez **Assistance à distance** puis cliquez dessus.
* Vérifiez que l'option **Autoriser les connexions d'assistance à distance vers cet ordinateur** est **cochée**

![](https://i.postimg.cc/4yjzXjGN/assistance.png)

-----

# Monter une partition Windows sous Linux

Lister les disques et les partitions : `fdisk -l` 
Monter un disque dans un point de montage : `mkdir /mnt/windows` puis `mount /dev/sda1 /mnt/windows`  
Pour vérifier l'état d'une partition NTFS : `ntfsfix /dev/sdXY`  

Si vous rencontrez un message d'erreur indiquant que la partition est en mode « hibernation » ou « démarrage rapide », vous devrez désactiver ces fonctionnalités dans Windows avant de tenter de monter la partition. Si vous ne pouvez pas démarrer Windows pour désactiver ces fonctionnalités, vous pouvez forcer le montage à l'aide de l' remove_hiberfileoption correspondante (à utiliser avec précaution, car cela pourrait entraîner une perte de données).
`mount -o remove_hiberfile /dev/sda1 /mnt/windows`  



# Réinitialiser le mot de passe d'un compte local avec la commande **chntpw**  

- Utiliser un live CD ou une distribution Linux et booter dessus.   

**Identifier la partition Windows** 
- lister les partitions disponibles : `sudo fdisk -l`
_en règle général, il faudra choisir la partition la plus grosse, c'est celle qui contient le système_ 

![](https://i.ibb.co/Pvt4zmRW/1-selectionpartition.png) 


**Créer un point de montage**
- Créer un dossier pour le point de montage :  `sudo mkdir /mnt/windows`  
- Monter la partition NTFS Windows dans _/mnt/windows_ :  `sudo mount /dev/sda1 /mnt/windows`  

Si vous rencontrez un message d'erreur indiquant que la partition est en mode « _hibernation_ » ou « _démarrage rapide_ », vous devrez désactiver ces fonctionnalités dans Windows avant de tenter de monter la partition. Si vous ne pouvez pas démarrer Windows pour désactiver ces fonctionnalités, vous pouvez forcer le montage à l'aide de l'option _remove_hiberfile_ :  `sudo mount -o remove_hiberfile /dev/sda1 /mnt/windows`  

Si vous avez ce message : _Windows is hibernated, refused to mount. Remount failed: Operation not permitted_  
Utilisez la commande : `mount -t nfts-3g -o remove_hiberfile /dev/sdXY /media/Windows`  

![](https://i.ibb.co/JFyH81Vw/2-mountpartition.png) 

**Utiliser Chntpw pour réinitialiser le mot de passe**   

- Accédez au répertoire SAM : la base de données SAM se trouve dans le répertoire **Windows\System32\config** de votre partition Windows. :  `cd /mnt/windows/Windows/System32/config`     
- Exécuter Chntpw : `sudo chntpw -i SAM`   
_Chntpw vous présentera un menu d'options._    

Sélectionnez le compte utilisateur : Chntpw affichera la liste des comptes utilisateurs présents dans la base de données SAM. Identifiez le compte dont vous souhaitez réinitialiser le mot de passe et notez son RID (identifiant relatif).  

Sélectionnez les options de réinitialisation du mot de passe  
Vous disposez de plusieurs options pour réinitialiser votre mot de passe :   

* Option 1 : **Effacer le mot de passe utilisateur** : C’est l’option la plus courante et recommandée. Elle supprime le mot de passe actuel et vous permet de vous connecter sans mot de passe. Windows vous invitera à créer un nouveau mot de passe lors de votre prochaine connexion.   
* Option 2 : **Déverrouiller et activer le compte utilisateur** : Si le compte est désactivé ou verrouillé, cette option le déverrouillera et l’activera.    
* Option 3 : **Promouvoir l’utilisateur au rang d’administrateur** : Cette option élève les privilèges de l’utilisateur au niveau d’administrateur. Utilisez cette option avec précaution, car elle peut engendrer des failles de sécurité.    

Confirmez les modifications : Chntpw vous demandera de confirmer les modifications. Choisissez **yes** et appuyez sur Entrée.  

Enregistrez les modifications : Chntpw vous invitera à enregistrer les modifications dans la base de données SAM. Tapez «**q**» pour quitter pour quitter, puis **y** « **reconfirmer** » pour enregistrer les modifications.  

**Démontage de la partition Windows et redémarrage**   
- Démontez la partition Windows :  `sudo umount /mnt/windows`      
- Redémarrez votre ordinateur

![](https://i.ibb.co/C5ZR9Rf2/3-changepwd.png)


