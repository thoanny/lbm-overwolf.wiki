Chaque succès peut être agrémenté d'un conseil, lui-même augmenté d'un bouton utile pour copier un *chat code* et d'un lien.

Les conseils sont faciles à repérer pour chaque succès : sous le titre du succès, le texte est précédé d'un symbole, un "i" dans un cerle.

## Exemples

### Cueilleur quotidien des Cimefroides (1985)
```JS
1985: {
    "mask": "Récoltez du raisin au dessous du Point de passage de la Gueule du Démon %btn% ou dans votre instance personnelle à la Loge du chasseur (Norn).<br />Consultez notre %link%.",
    "link_title": "guide de l'instance personnelle",
    "link_url": "%lbm%/les-guides-du-passager/farm/l-instance-personnelle.html",
    "btn": "[&BOYAAAA=]"
  },
```

### Puzzle de saut "La Folie de Delirius" quotidien (1885)

```JS
1885: {
    "mask": "Rendez-vous au nord du Point de Passage de Terra Carorunda %btn%.<br />Voir la vidéo de la SaDo Expedition : %link%.",
    "btn": "[&BAECAAA=]",
    "link_url": "%yt%/86KpGTIS9_Q",
    "link_title": "Folie de Delirius"
  },
```

### Expert quotidien en événements de la Forêt de Caledon (1940)

```JS
1940: {
    "mask": "Wiki : %link%.",
    "link_title": "Forêt de Caledon",
    "link_url" : "%wiki%/For%C3%AAt_de_Caledon#.C3.89v.C3.A8nements"
  },
```

### Niveau 3 quotidien de la fractale du Réacteur de Thaumanova (2895)

```JS
2895: {
    "mask": "Consultez notre guide %link%.<br /><small>RA : Niv. 55 = 70 ; Niv. 64 = 86.</small>",
    "link_url": "%lbm%/expeditions/fractales-des-brumes/le-reacteur-thaumanova.html",
    "link_title": "Réacteur de Thaumanova"
  },
```

## %link%

Remarquez que chaque URL vers le site LBM, le Wiki français et les vidéos YouTube ne sont pas complets, mais précédés d'une portion de texte entre signes "%". L'utilisation de ces masques n'est pas obligatoire mais fortement recommandée.

Les préfixes suivants sont remplacés par l'URL correspondante, s'ils sont utilisés dans l'attribut `"link_url"` : 
* `%lbm%` : http://www.lebusmagique.fr/pages
* `%wiki%` : https://wiki-fr.guildwars2.com/wiki
* `%yt%` : https://youtu.be

`%link%` sera remplacé par un lien vers une page `"link_url"` et dont l'intitulé est `"link_title"`.

## %btn%
`%btn%` sera remplacé par un bouton cliquable, copiant son contenu `"btn"` dans le presse-papier de l'utilisateur.