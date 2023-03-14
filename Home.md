# Utiliser JAVA sur VSCode Linux

## Etape 1 : Installer un kit de développement Java (JDK) tel que [Oracle SE JDK](https://www.oracle.com/java/technologies/downloads/)

**Télécharger le fichier [openjdk-19.0.2_linux-x64_bin.tar.gz](https://download.java.net/java/GA/jdk19.0.2/fdb695a9d9064ad6b064dc6df578380c/7/GPL/openjdk-19.0.2_linux-x64_bin.tar.gz)**
```
wget --no-check-certificate -c --header "Cookie: oraclelicense=accept-securebackup-cookie" https://download.oracle.com/java/19/latest/jdk-19_linux-x64_bin.tar.gz
```

**Créer et accéder au répertoire "jvm"**
```
cd /
sudo mkdir /usr/lib/jvm
cd /usr/lib/jvm
```

**Extraire le fichier jdk-19-linux-x64_bin.tar.gz dans le répertoire jvm**
Pour un système Linux en français
```
sudo tar -xvzf ~/Téléchargement/openjdk-19.0.2_linux-x64_bin.tar.gz
```
Pour un système Linux en anglais
```
sudo tar -xvzf ~/Downloads/openjdk-19.0.2_linux-x64_bin.tar.gz
```

## Etape 2 : Configurer l'environnement

**Entrer la commande suivante pour ouvrir le fichier des variables d'environnement**
```
sudo nano /etc/environment
```

**Ajouter à la fin de la 1ère ligne sans oublier le séparateur ':'**
```
/usr/lib/jvm/jdk-19.0.2/bin
```

**Ajouter une seconde ligne avec**
```
JAVA_HOME="/usr/lib/jvm/jdk-19.0.2"
```

**Enregistrer les modifications `Ctrl+O`**

**Fermer l'éditeur `nano` avec `Ctrl+X`**

**Mettre à jour les raccourcis alternatifs**
```
sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk-19.0.2/bin/java" 0
sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk-19.0.2/bin/javac" 0
sudo update-alternatives --set java /usr/lib/jvm/jdk-19.0.2/bin/java
sudo update-alternatives --set javac /usr/lib/jvm/jdk-19.0.2/bin/javac
```

**Vérifiez que les raccourcis alternatifs ont bien été mis à jour**
```
update-alternatives --list java
update-alternatives --list javac
```

**Vérifiez que le JDK est bien installé**
```
java -version
```

## Etape 3 : Dans VSCode

1. Installer le [pack d'extension pour Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
2. `Ctrl+Maj+P` puis rentrez `Java : Conseils pour les débutants` pour lancer le guide
3. Copier le code Hello.java
4. Créer un nouveau fichier `.java`
5. Exécuter le code copié
