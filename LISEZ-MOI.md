# Mon site : mode d'emploi

Le site est maintenant séparé en deux :

- **le design** : `index.html`. Vous n'avez plus besoin d'y toucher ;
- **le contenu** : le dossier `data/` (textes, publications, cours, quiz…). Vous le modifiez depuis un **espace d'administration avec des formulaires**, sans écrire de code.

L'espace d'administration est **Pages CMS** (https://app.pagescms.org). Il est gratuit et se connecte avec votre compte GitHub. Chaque fois que vous enregistrez, le site en ligne se met à jour tout seul en 1 à 2 minutes.

---

## 1. Mettre le site en ligne (une seule fois)

1. Créez un compte gratuit sur https://github.com si vous n'en avez pas.
2. Créez un dépôt (bouton **New repository**) :
   - nommez-le `VOTRE-PSEUDO.github.io` (par exemple `rolphyao.github.io`). Le site aura alors l'adresse `https://rolphyao.github.io` ;
   - cochez **Public**, puis **Create repository**.
3. Cliquez sur **uploading an existing file** et glissez **tout le contenu** du dossier décompressé, y compris :
   - les dossiers `data`, `images` et `cours` ;
   - les fichiers `.pages.yml` et `.nojekyll`. Ils commencent par un point : sur Windows et Mac, ils peuvent être cachés. Vérifiez qu'ils apparaissent bien dans la liste sur GitHub.
4. Ajoutez votre photo dans le dossier `images/`, sous le nom **`photo.jpg`**. Vous pourrez aussi la changer plus tard depuis l'administration.
5. Cliquez sur **Commit changes**.
6. Allez dans **Settings → Pages**. Sous *Build and deployment*, choisissez **Deploy from a branch**, puis la branche **main** et le dossier **/ (root)**. Cliquez sur **Save**.
7. Après 1 à 2 minutes, votre site est en ligne à l'adresse indiquée sur cette page.

**Aperçu sur les réseaux sociaux :** ouvrez `index.html` sur GitHub (icône crayon ✏️) et remplacez les deux occurrences de `ADRESSE-DU-SITE` par votre adresse réelle, par exemple `rolphyao.github.io`. Ainsi, votre photo s'affiche quand vous partagez le lien sur WhatsApp ou LinkedIn.

---

## 2. Ouvrir l'espace d'administration

1. Allez sur **https://app.pagescms.org**. Il y a aussi un lien « Administration » en bas de votre site.
2. Cliquez sur **Sign in with GitHub**.
3. La première fois, autorisez l'application Pages CMS sur votre dépôt `….github.io`.
4. Choisissez votre dépôt : le menu de gauche affiche les 10 rubriques du site.

| Rubrique de l'administration | Ce qu'elle contient |
|---|---|
| 1. Accueil & coordonnées | Nom, photo, présentation, courriel, ORCID, LinkedIn, chiffres clés, WhatsApp, prise de rendez-vous |
| 2. À propos & parcours | Diplômes, expériences, certifications (avec le lien de vérification PMP), expertises, frise |
| 3. Recherche | Problématique, axes, démarche |
| 4. Publications | Liste des articles (triés automatiquement par année) |
| 5. Projets & encadrement | DEFEND-SDN, autres projets, encadrement |
| 6. Enseignement | Postes, démarche pédagogique, domaines, outils |
| 7. Cours à télécharger | Vos PDF de cours et d'exercices |
| 8. Quiz, glossaire & conseils | Questions du quiz, termes du glossaire, 10 réflexes, article |
| 9. Formations proposées | Les 3 offres de formation |
| 10. Contact & collaborations | Façons de collaborer, bandeau, formulaire |

Après chaque modification, cliquez sur **Save**. Le site en ligne est à jour 1 à 2 minutes plus tard. Si l'ancienne version reste affichée, actualisez la page.

---

## 3. Exemples courants

**Ajouter une publication**
Rubrique *4. Publications* → **Add an entry** en bas de la liste. Remplissez l'année, le titre, les auteurs, la conférence, le résumé et le DOI, puis **Save**.
Pensez à mettre à jour le chiffre « Publications sélectionnées » dans *1. Accueil & coordonnées → Chiffres clés*.

**Ajouter un cours en PDF**
Rubrique *7. Cours à télécharger* → **Add an entry** → remplissez le titre et la catégorie → dans **Fichier**, envoyez votre PDF → **Save**.
Le PDF est rangé automatiquement dans le dossier `cours/`. Les filtres par catégorie apparaissent dès qu'il y a deux catégories différentes.

**Ajouter une question au quiz**
Rubrique *8* → *Quiz* → **Add an entry**. Écrivez la question et les réponses, puis indiquez le **numéro** de la bonne réponse (1 = la première).

**Changer la photo**
Rubrique *1* → *Photo de profil* → choisissez ou envoyez une nouvelle image.

**Afficher le lien de vérification PMP**
Rubrique *2* → *Certifications* → PMP → collez le lien dans *Lien de vérification*.

**Activer WhatsApp ou la prise de rendez-vous**
Rubrique *1* → remplissez *Numéro WhatsApp* (ex. `22670000000`) ou *Lien de prise de rendez-vous*. Les boutons apparaissent automatiquement. Si le champ est vide, le bouton reste caché.

**Recevoir le formulaire de contact par courriel sans ouvrir la messagerie du visiteur**
Créez un formulaire gratuit sur https://formspree.io, puis collez son adresse (`https://formspree.io/f/…`) dans *Adresse Formspree* (rubrique 1).

---

## 4. Le français et l'anglais

- Les **textes longs** ont deux cases : **Français** et **English**. Si vous laissez la case anglaise vide, le texte français s'affiche aussi en anglais.
- Les **étiquettes** (mots-clés, outils, matières) tiennent sur une seule case. Pour les traduire, utilisez une barre verticale :
  `Cybersécurité | Cybersecurity`. Sans `|`, le même mot sert dans les deux langues (pratique pour *Mininet*, *Python*…).

---

## 5. Voir le site sur mon ordinateur (facultatif)

Si vous ouvrez `index.html` d'un double-clic, le navigateur bloque la lecture du dossier `data/` et affiche un message d'erreur. C'est normal. Pour voir le site en local, ouvrez un terminal dans le dossier du site et tapez :

```
python -m http.server 8000
```

puis ouvrez http://localhost:8000 dans le navigateur.

---

## 6. En cas de problème

- **Le site affiche « Le contenu du site n'a pas pu être chargé »** : un fichier de `data/` a probablement été modifié à la main et contient une erreur (virgule en trop, guillemet oublié). Le message indique lequel. Sur GitHub, ouvrez l'onglet **History** de ce fichier pour revenir à la version précédente.
- **Une modification n'apparaît pas** : attendez 2 minutes, puis actualisez la page (Ctrl + F5 sur ordinateur).
- **Tout l'historique est conservé** sur GitHub : aucune modification n'est définitive, vous pouvez toujours revenir en arrière.
