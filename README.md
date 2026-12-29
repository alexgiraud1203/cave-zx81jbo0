# La cave d'Alexandre

Application de consultation de la cave, en HTML autonome, pensée pour le téléphone.

**En ligne :** https://alexgiraud1203.github.io/cave-zx81jbo0/

Dépôt : `alexgiraud1203/cave-zx81jbo0`. Il est public (Pages ne marche pas autrement sur un
compte gratuit) mais `robots.txt` et une balise `noindex` tiennent la page hors des moteurs
de recherche.

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application. Un seul fichier, données comprises. C'est le seul fichier indispensable. |
| `cave.json` | Les données seules, si tu veux les réutiliser ailleurs. |
| `etiquettes/` | Les photos d'étiquettes, à compléter au fil de l'eau. |
| `outils/` | Les scripts qui regénèrent l'application depuis l'Excel. |

## Republier après une mise à jour

Sur https://github.com/alexgiraud1203/cave-zx81jbo0 : `Add file` → `Upload files`,
dépose `index.html` et `cave.json`, puis `Commit changes`. Le site se redéploie tout seul
en une minute.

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
