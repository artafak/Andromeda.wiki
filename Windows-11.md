
### Préparer une clé usb d'installation Windows 11  
#### Avec l'outil Microsoft   
* Télécharger l'outil [Media Creation Tool](https://go.microsoft.com/fwlink/?linkid=2156295)  

#### Avec Ventoy  
* Télécharger [Ventoy](https://www.ventoy.net/en/download.html)  
* Télécharger l'ISO de Windows 11 [Win11_24H2_French_x64.iso](https://wid.lecrabeinfo.net/?file=Win11_24H2_French_x64)  
/!\ Ventoy ne prend pas en charge le _secure boot_ ni l'UEFI  

#### Avec Rufus   
* Télécharger [Rufus](https://rufus.ie/downloads/)   
* Télécharger l'ISO de Windows 11 [Win11_24H2_French_x64.iso](https://wid.lecrabeinfo.net/?file=Win11_24H2_French_x64)   
* Suivre la procédure [ici](https://www.malekal.com/creer-une-cle-usb-installation-de-windows-11-avec-rufus/)   


### Téléchargement direct des ISO de Windows 11   
sur [lecrabeinfo.net](https://lecrabeinfo.net/tutoriels/telecharger-iso-windows-11/) 
sur [massgrave.dev](https://massgrave.dev/genuine-installation-media)  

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



***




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

### Enlever les bloatwares Microsoft/tiers

* Ouvrir PowerShell en Administrateur   
* exécuter la commande suivante : `& ([scriptblock]::Create((irm "https://debloat.raphi.re/")))`   

(source : [Win11Debloat](https://github.com/Raphire/Win11Debloat))   

### Activer Microsoft Windows 11 sans outils

* Ouvrir PowerShell en Administrateur 
* exécuter la commande suivante : `irm https://get.activated.win | iex`

![](https://i.postimg.cc/WpyCH7K5/activate.png) 

(Source : [Commentcamarche.net](https://www.commentcamarche.net/applis-sites/bureautique/31029-technique-secrete-windows-office-gratuits/))
