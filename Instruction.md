# Configuration

***
## Configuration of the VM
Ajout des logiciels:
* elinks
* vim
* apache2

### Ajout de Apache2
Sous CentOs, les commandes sont différentes (source : [https://www.microlinux.fr/apache-centos-7/](https://www.microlinux.fr/apache-centos-7/))

`sudo yum install httpd`

Pour lancer : 

`sudo systemctl enable httpd
 sudo systemctl start httpd`

Pour vérifier  : 
Lancer en local la page localhost. Grâce à l'outil `elinks` , on peut afficher la page Web dans le terminal/consol (astruce 👍 )

