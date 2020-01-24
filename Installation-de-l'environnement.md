# Metasploitable3 : Téléchargement et Installation
Metasploitable3 est une VM créée spécialement pour contenir un large nombre de vulnérabilités. Elle est destinée à être utilisée pour apprendre et tester les exploits avec [metasploit](https://github.com/rapid7/metasploit-framework). <br>
Metasploitable3 est distribué sous une licence BSD. <br>
Dans ce TP, nous allons installer un environnement avec une VM metasploitable3. Pour ce faire, nous utiliserons des images pré-faites et disponibles sur Github.com/rapid7 <br><br>
## Prerequis :
1. [Vagrant](https://www.vagrantup.com/) : Vagrant est un outil pour construire et gérer des environnements de machines virtuelles dans un seul flux de travail.<br>
**Installation : ** Télécharger le paquet .deb à partir de https://www.vagrantup.com/downloads.html. Quand le téléchargement est terminé, installer le paquet : <br>
`sudo dpkg -i nom_du_paquet_telecharge.deb`<br><br>
Installer le plugin vagrant-reload : <br>
`vagrant plugin install vagrant-reload` <br>
2. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
Si VirtualBox n'est pas installé, installer-le en faisant : <br>
`sudo apt-get install virtualbox`

## Téléchargement des images pré-faites
