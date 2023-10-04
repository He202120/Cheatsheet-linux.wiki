## **La commande scp**
Permet de transfer un fichier d'un pc à un autre (je l'ai utilisé pour transferer des fichiers vers un vps)  
`scp <nom du fichier> <remote_username>@<ip de la machine>:/remote/directory`

## **La commande zip et unzip**
Permet de zip un fichier   
`zip <nom du fichier zip> <le nomd du ou des fichiers a zip>`

Permet de unzip un fichier  
`unzip <nom du fichier zip>`

## **La commande tree**
Permet d'afficher la hiérarchie d'un répertoire  
`tree <le répertoire parent>`

## **La commande netstat**
Permet d'afficher des informations sur les connexions réseaux sur tout les ports   
`netstat -a`

Permet d'afficher les ports qui écoutent  
`netstat -l`

On peut aussi l'utiliser avec la commande grep pour filtrer le résultat    
`netstat -l | grep "<filtre>"`

## **La commande ping**
Permet de ping un serveur à l'aide de son addresse ip pour vérifier si notre machine peut communiquer avec  
`ping <ip du serveur>`

## **La commande ifconfig**
Permet d'afficher des informations sur les interfaces réseaux actives   
`ifconfig`

Permet d'afficher les interfaces réseaux actives et inactives  
`ifconfig -a`

Ou on peut préciser l'interfaces  
`ifconfig <nom de l'interface>`

## **La commande python**
Permet d'exécuter un script python    
`python <nom du fichier.py>`