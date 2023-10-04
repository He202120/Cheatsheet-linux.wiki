## **La commande cd**
Permet d'aller du répertoire courant vers le répertoire parent       
`cd ..`   

Permet d'aller au répertoire précédent   
`cd -`

Permet de revenir au répertoire home  
`cd ~` ou `cd`

Permet d'aller au répertoire racine  
`cd /`

Permet d'aller vers un répertoire grace à son chemin  
`cd <chemin du répertoire>`

## **La commande ls**
Permet d'afficher le contenu du répertoire courant  
`ls`

Permet d'afficher le contenu caché  
`ls -a`

Permet d'afficher différentes informations sur le contenu (exemple: la date de création,les permissions)  
`ls -l`

## **La commande pwd**
Permet d'afficher le chemin absolu du répertoire dans lequel on se trouve  
`pwd`

## **La commande cat**
Permet d'afficher le contenu d'un fichier directement dans la console (sans l'éditer)  
`cat <nom du fichier>`

## **La commande cp**
Permet de copier un fichier du répertoire courant à un autre  
`cp <nom d'un fichier> <chemin de la destination>`

Permet de copier un fichier d'un répertoire à un autre  
`cp <chemin du répertoire/nom du fichier> <chemin de la destination>`

Si l'on désire modifier le nom du fichier  
`cp <chemin du répertoire/nom du fichier> <chemin de la destination/nouveau nom du fichier>`

Permet de copier un répertoire  
`cp -r <chemin du répertoire> <destination>`

## **La commande mkdir**
Permet de créer un répertoire    
`mkdir <nom du répertoire>`

Pour créer des sous-répertoires    
`mkdir -p <nom du répertoire>/<nom du sous-répertoire>`

## **La commande mv**
Permet de déplacer des fichiers ou répertoires    
`mv <chemin ou nom du répertoire> <chemin de la destination>`

Permet aussi de renomer un fichier  
`mv <nom du fichier> <nouveau nom>`

## **La commande rm**
Permet de supprimer un fichier  
`rm <nom du fichier>`

Permet aussi de supprimer un répertoire et tout son contenu  
`rm -rf <nom du répertoire>`

## **La commande rmdir**
Permet de supprimer un répertoire  
`rmdir <nom du répertoire>`

## **La commande man**
Permet afficher des informations sur une commande  
`man <nom de la commande>`

## **La commande touch**
Permet de créer un fichier  
`touch <nom du fichier>`

## **La commande chmod**
Permet de gérer les permissions sur les répertoires et fichiers  
`chmod <u(utilisateur)g(groupe)o(autre)=<r(lecture)w(write)x(exécution)> <nom du fichier ou répertoire>`

## **La commande grep**
Permet de prendre les phrase dans un fichier qui contient un mot   
`grep <mot a filter> <nom d'un fichier>`

## **La commande nano**
Permet d'ouvrir un éditeur de texte pour un fichier  
`nano <nom du fichier>`

## **La commande tail**
Permet d'afficher les x dernières lignes d'un fichier  
`tail -n 3 <nom du fichier>`

## **La commande clear**
Permet de nettoyer l'interface de commande  
`clear`


