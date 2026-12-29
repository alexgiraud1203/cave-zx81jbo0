# La cave d'Alexandre

Application de consultation de la cave, en HTML autonome, pensée pour le téléphone.

**En ligne :** une fois publiée, l'adresse est `https://<ton-compte>.github.io/<nom-du-depot>/`

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application. Un seul fichier, données comprises. C'est le seul fichier indispensable. |
| `cave.json` | Les données seules, si tu veux les réutiliser ailleurs. |
| `etiquettes/` | Les photos d'étiquettes, à compléter au fil de l'eau. |
| `outils/` | Les scripts qui regénèrent l'application depuis l'Excel. |

## Publier sur GitHub Pages

1. Crée un dépôt **privé** sur GitHub (une cave et sa valorisation n'ont pas à être publiques).
2. Dépose le contenu de ce dossier à la racine du dépôt.
3. Dans le dépôt : `Settings` → `Pages` → `Source` = `Deploy from a branch`, branche `main`, dossier `/ (root)`.
4. Au bout d'une minute, l'adresse s'affiche en haut de cette même page.

Note : GitHub Pages sert les pages d'un dépôt privé **publiquement** sur les comptes
gratuits. Si tu ne veux pas que l'adresse soit accessible à qui la connaît, il faut
un compte GitHub Pro (Pages privées) ou un autre hébergeur avec mot de passe.
Dis-le moi, je te propose une solution.

## Sur le téléphone

Ouvre l'adresse dans Safari ou Chrome, puis « Ajouter à l'écran d'accueil ».
L'application s'ouvre alors en plein écran, comme une application installée.

## Mettre à jour après modification de l'Excel

```bash
cd outils
python3 cave_build.py "/chemin/vers/MASTER WINE CAVE V2.xlsx" ..
python3 build_app.py ..
```

Le premier script relit l'Excel et réécrit `cave.json` ; le second réassemble
`index.html`. Il ne reste qu'à pousser sur GitHub.

## Photos d'étiquettes

Voir `etiquettes/LISEZ-MOI.txt`. Le nom de fichier attendu pour chaque vin est
affiché dans l'application, en bas à droite de sa fiche, et listé dans
`etiquettes/_noms-de-fichiers.csv`.

## Cotes

La cote affichée est celle enregistrée dans l'Excel, pas un relevé en direct.
Chaque fiche a un bouton qui ouvre la cote du jour sur iDealwine.

Les conditions générales d'iDealwine (section XVI bis) interdisent le
téléchargement massif ou systématique de leurs pages de cotation et la
constitution d'une base de prix dérivée. L'application ne relève donc aucune
cote automatiquement : la mise à jour passe par l'export de ta cave iDealwine
ou par un relevé ponctuel, vin par vin.
