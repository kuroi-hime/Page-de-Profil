# page de profile
Création d'une Page de Profile en HTML et CSS.

## Objectif du Projet
L’objectif de cet exercice est de recréer une page de profile inspirée du design Instagram fourni, en utilisant HTML et CSS. Le but est de :
1. Se familiariser avec la structure d'une page de profile.
2. Pratiquer l’utilisation de Flexbox et CSS Grid pour le positionnement des éléments.
3. Renforcer la compréhension des propriétés CSS pour le stylisme et l’esthétique.

## Mise en Page et Structure
Flexbox et Grid sont deux systèmes de mise en page CSS puissants : Flexbox gère les alignements en une seule dimension (ligne ou colonne), tandis que Grid permet des mises en page bidimensionnelles (lignes et colonnes).

### 🧱 Flexbox : Mise en page unidimensionnelle
Flexbox est idéal pour aligner les éléments dans une seule direction — soit horizontalement (ligne), soit verticalement (colonne).

#### 🔑 Concepts principaux
display: flex : active le mode Flexbox sur un conteneur.
flex-direction : définit l’orientation (row, column, etc.).
justify-content : aligne les éléments sur l’axe principal (ex. : center, space-between).
align-items : aligne les éléments sur l’axe secondaire (ex. : stretch, center).
flex-grow, flex-shrink, flex-basis : contrôlent la taille des éléments flexibles.
order : change l’ordre visuel des éléments sans modifier le HTML.
#### ✅ Exemple d'utilisation dans le code
```CSS
body {
  background: rgb(55, 55, 55);
  font-family: 'Inter', serif;
  display: flex; /*choix d'affichage*/
  justify-content: center; /*aligner les éléments horizontalement*/
  align-items: center; /*aligner les éléments verticalement */
  height: 100vh;
  width: 100vw;
}
```

### 🧮 Grid : Mise en page bidimensionnelle
Grid est conçu pour organiser les éléments en lignes et colonnes, parfait pour des mises en page complexes.

#### 🔑 Concepts principaux
display: grid : active le mode Grid sur un conteneur.
grid-template-columns / grid-template-rows : définissent la structure du quadrillage.
grid-gap ou gap : espace entre les lignes et colonnes.
grid-column / grid-row : positionnent les éléments dans la grille.
grid-area : nomme et place les zones de grille.
#### ✅ Exemple d'utilisation dans le code
```CSS
footer {
  display: grid; /*choix d'affichage*/
  grid-template-columns: repeat(5, 1fr); /*division en 5 colonnes*/
  align-items: center; /*centrer les éléments*/
  justify-items: center; /*centrer les éléments*/
}
```