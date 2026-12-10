# Rapport TP3 de Cybersec NOM PRÉNOM

## Attaque 1: BD fuitée et mots de passe

1. Ouvrir la base de donné fuitée
![Titre de l'image](./assets/Etape1-1.png)
2. Passé les code haché sur CrackStation
![Titre de l'image](./assets/Etape1-2.png)
3. Enregistrer les mots de passe trouver.


### Correctif implanté

Installer BCrypt sur le program et changer la façon dont les mots de passe sont hacher. https://github.com/SamLaBrie/3S4-TP3-Labrie-Samuel

1. Créé un compte
![Titre de l'image](./assets/Etape1-3.png)
2. Voir le profil
![Titre de l'image](./assets/Etape1-4.png)
3. Passé le hache du mot de passe dans CrackStation
![Titre de l'image](./assets/Etape1-5.png)

## Attaque 2: BD fuitée et chiffrement

1. Ouvrir la base de donné fuitée
![Titre de l'image](./assets/Etape1-1.png)
2. Trouver une translation 1:1 pour les NAS chiffré
![Titre de l'image](./assets/Etape2-1.png)
3. Trouver la methode utiliser pour chiffer la NAS
![Titre de l'image](./assets/Etape2-2.png)

### Correctif implanté

Description du correctif et lien vers le(s) commit(s).

Où est stockée la clé et pourquoi.

Preuve que l'attaque ne fonctionne plus avec étapes + capture d'écran

## Attaque 3: Injection SQL (version originale)

1. Ouvrir l'application
![Titre de l'image](./assets/Etape3-1.png)
2. Ajouter du code SQL à la création du compte. 
![Titre de l'image](./assets/Etape3-2.png)
![Titre de l'image](./assets/Etape3-3.png)
3. Créé un compte dont le nom change le mot de passe d'un autre compte.
![Titre de l'image](./assets/Etape3-4.png)
4. Se connecter au compte attaqué.
![Titre de l'image](./assets/) _incapable de me connecté malgré que le hash sois bon_

### Correctif implanté

Changer le entré de formulaire afin de convertir les informations entré sous forme de brute par l'utilisation de paramêtre.



1. Ajouter du SQl à la création du compte.
![Titre de l'image](./assets/Etape3-6)
2. Afficher les information du compte.

