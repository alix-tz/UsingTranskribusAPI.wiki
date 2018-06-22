# Créer l'environnement virtuel pour utiliser le script

Votre environnement virtuel doit fonctionner avec python3. 

## Linux
Dans un terminal lancé depuis le dossier UsingTranskribusAPI/ :  
`virtualenv .venv -p python3`  
> si vous nommez l'environnement virtuel différemment, pensez à mettre **.gitignore** à jour.

Pour lancer l'environnement virtuel :  
`source .venv/bin/activate`
Pour installer les packages nécessaires :  
`pip install -r requirements.txt`