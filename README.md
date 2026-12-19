# Correctif mobile : page « Groupe Caplaser »

Proposition de correction d'un défaut d'affichage sur mobile, constaté en décembre 2026 sur
[caplaser.fr/groupe-caplaser](https://caplaser.fr/groupe-caplaser/).

Travail personnel réalisé dans le cadre d'une candidature. Ce dépôt n'est pas un projet officiel de Caplaser.

## Le résultat

| Avant | Après |
|---|---|
| <img src="captures/avant.png" width="320" alt="Avant : le texte dépasse du cadre sombre à droite"> | <img src="captures/apres.png" width="320" alt="Après : le texte reste dans le cadre"> |

## La cause

Sous 700 px de large, dans la feuille de style du thème (`style.css`) :

- le cadre occupe `80vw`, avec 15 px de marge intérieure de chaque côté ;
- le titre et le paragraphe placés dans ce cadre font aussi `80vw`.

Le texte commence donc 15 px plus loin que le bord gauche du cadre et le dépasse de 15 px à droite.

## La correction

```css
@media screen and (max-width: 700px) {
  .page-header-container .page-header-container-title-h2,
  .page-header-container .page-header-container-title-p {
    width: 100% !important;
    -webkit-hyphens: auto;
    hyphens: auto;
  }

  /* Ne pas couper les noms de marques et de villes */
  .page-header-container .page-header-container-title-p a {
    -webkit-hyphens: manual;
    hyphens: manual;
  }
}
```

- `width: 100%` : le texte prend la largeur disponible dans le cadre, et non celle de l'écran.
- Le texte reste justifié, comme dans la version d'origine.
- `hyphens: auto` : la césure automatique réduit les grands espaces entre les mots sur un écran étroit.
- `hyphens: manual` sur les liens : évite de couper les noms de marques et de villes.
- `!important` sur la largeur : nécessaire, car la règle existante l'utilise déjà.

Le code est dans [`correctif.css`](correctif.css), à placer après les règles existantes de `style.css`.

## Les mesures

| Largeur d'écran | Version | Bord droit du cadre | Bord droit du texte |
|---|---|---|---|
| 402 px | avant | 362 px | 377 px |
| 402 px | après | 362 px | 347 px |
| 1280 px | avant et après | 1152 px | 693 px (inchangé) |

## Les limites du test

- Test réalisé dans Chrome, sur une copie locale de la page et sans ses scripts. Il reste à vérifier dans Safari, sur iPhone.
- Les classes corrigées peuvent servir à d'autres pages du site : elles sont à contrôler avant une mise en ligne.
