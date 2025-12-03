# Création automatisée d'un nouveau projet .NET Core sous Linux et VS Code

Le script bash **setup-dotnet-project.sh** réalise automatiquement les actions suivantes : 

1. Demande à l'utilisateur de saisir un nom de nouveau projet .NET Core (par défaut "ConsoleAppAuto").
2. Crée la structure d'un projet .NET Core avec son NameSpace et la méthode "main" : 
```bash
dotnet new console --use-program-main -o ConsoleAppName
```
3. Crée le répertoire .vscode
4. Crée et écrit directement le contenu des fichiers launch.json et tasks.json avec la configuration qui permet de débugger dans le terminal intégré de VS Code.

## Comment utiliser le script **setup-dotnet-project.sh**
1. Télécharger le script **setup-dotnet-project.sh**
2. Le rendre exécutable : 
```bash
chmod +x setup-dotnet-project.sh
```
3. L'exécuter : 
```bash
./setup-dotnet-project.sh
```
4. Ouvrir projet dans VS Code.
Se placer dans le répertoire du nouveau projet puis :
```bash
code .
```
**Tout sera prêt pour le débogage !**

**Attention :** Lors de la première ouverture du projet dans VsCode, il faut attendre que le dossier « ./bin » soit bien généré avant de commencer à débugger (message « processing namespace in background » en bas à gauche de VS Code dans « Projects ». Cela ne dure que quelques secondes).

## Pour exécuter le projet dans le terminal linux
Placez-vous dans le dossier du projet et exécutez la commande : 
```bash
dotnet run
```
