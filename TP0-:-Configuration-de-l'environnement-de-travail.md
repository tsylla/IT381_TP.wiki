# Metasploitable3 : Téléchargement et Installation
Metasploitable3 est une VM créée spécialement pour contenir un grand nombre de vulnérabilités. Elle est destinée à être utilisée pour apprendre et tester les exploits avec [metasploit](https://github.com/rapid7/metasploit-framework). <br>
Metasploitable3 est distribuée sous une licence BSD. <br>
Dans ce TP, nous allons installer un environnement avec une VM metasploitable3. Pour ce faire, nous utiliserons des images pré-construites et disponibles sur Github.com/rapid7 <br><br>
## Prerequis :
1. [Vagrant](https://www.vagrantup.com/) : Vagrant est un outil pour construire et gérer des environnements de machines virtuelles dans un seul flux de travail.<br>
**Installation : ** Téléchargez le paquet .deb à partir de https://www.vagrantup.com/downloads.html. Quand le téléchargement est terminé, installez le paquet : <br>
`sudo dpkg -i nom_du_paquet_telecharge.deb`<br><br>
Installez le plugin vagrant-reload : <br>
`vagrant plugin install vagrant-reload` <br>
2. [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
Si VirtualBox n'est pas installé, installez-le en faisant : <br>
`sudo apt-get install virtualbox`
## Alternative : Windows
Téléchargez et installez la version Windows de Vagrant : https://www.vagrantup.com/downloads.html <br>
Téléchargez et installez VirtualBox : https://www.virtualbox.org/wiki/Downloads <br><br>
`mkdir metasploitable3-workspace ` <br>
`cd metasploitable3-workspace` <br>
`Invoke-WebRequest -Uri "https://raw.githubusercontent.com/rapid7/metasploitable3/master/Vagrantfile" -OutFile "Vagrantfile" ` <br>
`vagrant up`
## Téléchargement des images pré-construites
Nous allons utiliser les images pré-construites fournies sur https://app.vagrantup.com/rapid7/. Pour les utiliser, vous allez créer une répertoire de travail : <br>
`mkdir metasploitable3-workspace` <br>
`cd metasploitable3-workspace` <br>
`curl -O https://raw.githubusercontent.com/rapid7/metasploitable3/master/Vagrantfile && vagrant up` <br>
Cela va un premier temps télécharger un fichier de configuration qui sera par la suite utilisé pour télécharger les VMs metasploitable3 : Windows 2008 et Ubuntu 14.04. Cela devra prendre environ une vingtaine de minutes avec une très bonne connexion Internet. <br>
Lorsque ces actions sont terminées, ouvrez VirtualBox. Vous devriez voir deux machines virtuelles supplémentaires. <br>
![Metasploitable_VM_In_Vbox](https://github.com/tidiosky/IT381_TP/blob/tidiosky-img-1/VM_In_virtualbox.png)
<br> Il est important de noter que les VM ne doivent pas être accessibles à partir d'Internet. Selectionnez alors metasploitable3-workspace_win2k8 et cliquez sur **Configuration**, puis sur **Réseau**.<br>
![VM_Network_setup](https://github.com/tidiosky/IT381_TP/blob/tidiosky-img-1/VM_Network_setup.png)<br>
Pour chaque interface réseau, sélectionnez comme **Mode d'accès réseau** **Réseau privé hôte**.<br>
![VM_Network_setup2](https://github.com/tidiosky/IT381_TP/blob/tidiosky-img-1/VM_Network_setup2.png)<br>
A présent, nous allons configurez l'affichage de la VM. Pour cela, cliquez sur **Affichage**, puis changer la valeur de la mémoire vidéo pour la ramener à **28 Mo**. <br>
![VM_display_setting](https://github.com/tidiosky/IT381_TP/blob/tidiosky-img-1/VM_display_setting.png)<br>
Pour terminer, nous allons désactiver le bureau à distance sur notre VM. Cliquez l'onglet **Bureau à distance** puis décochez la case **Activer le serveur**. <br>
![VM_remote_server_disabling](https://github.com/tidiosky/IT381_TP/blob/tidiosky-img-1/VM_remote_server_disabling.png)<br>
Puis cliquez sur **Ok** pour terminer et enregistrer la configuration. <br>
Sélectionnez la VM windows2k8 et cliquez sur **Démarrer**. Une fois, la machine démarrée, vous pouvez ouvrir une session avec le nom d'utilisateur **vagrant** et le mot de passe **vagrant**. <br>
![VM_login](https://github.com/tidiosky/IT381_TP/blob/tidiosky-img-1/vm_login.png)


## Kali Linux :
Si Kali n'est pas disponible, téléchargez son image ISO. Elle sera lancée en live sur une VM VirtualBox et nous pourrons méner toutes nos opérations pour la première fois. En revanche, pour une utilisation durable, notamment avec l'installation de plusieurs outils, il faudra alors installer Kali sur une VM.
Lien de téléchargement : https://cdimage.kali.org/kali-2022.3/kali-linux-2022.3-installer-i386.iso.