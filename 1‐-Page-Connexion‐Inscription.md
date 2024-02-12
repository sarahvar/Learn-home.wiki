# Page Inscription/Connexion

Cette page doit permettre à l'utilisateur de pouvoir accéder au site soit en tant qu'élève soit en tant que bénévole.

Objectif :

Permettre aux utilisateurs (apprenants et enseignants) de s'inscrire, de se connecter, de récupérer un mot de passe perdu...

## User Stories

**Scènario nominal :**
### L'utilisateur rejoint l'association 

1. Etant donné que je ne suis pas encore inscrit(e)
2. Quand j'accède à la page connexion.html
3. Et que je choisis mon profil élève ou bénévole
4. Et que je saisis ma date de naissance dans le champs "Date de naissance"
5. Et que je saisis mon identité dans le champs "Nom/Prénom" 
6. Et que je saisis mon email dans le champs "email"
7. Et que je choisis mon mot de passe dans le champs "Mot de passe"
8. Alors je suis inscrit(e) et accède à mon tableau de bord à l'URL/tableau-de-bord.html

**Scènario Alternative 1:**
### L'utlisateur a son mot de passe qui ne correspond pas aux critères

1. Etant donné que mon mot de passe n'est pas conforme, le message d'information m'indique le format attendu 
2. Quand je modifie ma saisie en fonction des critères demandés
3. Alors je suis inscrit(e) et accède à mon tableau de bord

**Scènario Alternative 2:**
### L'utilisateur doit récupérer son mot de passe

1. Etant donné que j'ai oublié mon mot de passe
2. Quand je suis sur la page connexion/inscription
3. Et que je clique sur le lien "mot de passe oublié ?"
4. Alors j'arrive sur un nouveau formulaire avec un champs pour rentrer mon email et un bouton "envoyer"
5. J'ai reçu(e) un mail avec un lien pour modifier mon mot de passe
6. Et que je clique sur le lien
7. Je modifie et confirme mon mot de passe
8. Alors je suis de retour sur la page de connection 

![image](https://github.com/sarahvar/Learn-home/assets/100738177/e66d3cbe-d2ea-4934-81c7-43c944e4bb88)




