# Créer une branche

Se positionner sur la branche `main` :
```
git checkout main
```
Récupérer les modifications distantes :
```
git pull origin main
```
Créer la branche liée à sa tâche depuis `main` :
```
git checkout -b nom_branche
```

# Pull request

Pour intégrer votre travail au projet, vous allez devoir créer une `Pull request`.  
  
Dans un premier, il est nécessaire d'envoyer votre branche sur le serveur distant :
```
git push origin nom_branche
```
Ensuite, dans l'onglet `Pull requests` de GitHub vous pourrez créer votre PR en sélectionnant votre branche :
  
![image](https://github.com/ThomasSEGALEN/pragmap/assets/73218293/83049945-4727-4f76-ae65-b540c79d5c2a)
  
Pensez ensuite à saisir la personne en charge de la revue de code :
  
![image](https://github.com/ThomasSEGALEN/pragmap/assets/73218293/09eea3fc-325b-4ef2-97ca-ee6f3089fca0)