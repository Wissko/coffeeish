# Coffeeish

Site de présentation d'un café, construit avec **Next.js, TypeScript et GSAP**. Le projet explore une direction visuelle éditoriale, une introduction vidéo et des transitions d'images au défilement.

**[Voir la démo](https://coffeeish.vercel.app)** · [Animation au défilement](src/components/ScrollStage.tsx) · [Page d'accueil](src/app/page.tsx)

## Ce que le projet montre

- Animation de masques SVG avec une timeline GSAP et ScrollTrigger dans `ScrollStage`.
- Composition de composants réutilisables pour les apparitions, le texte, le carrousel et les transitions de page.
- Navigation partagée entre les pages accueil, menu, présentation et contact.
- Métadonnées Next.js et Open Graph dans les layouts.
- Styles responsive avec Tailwind CSS, défilement Lenis et animations Framer Motion.

## Structure

```text
src/app/                 Routes et layouts Next.js
src/components/          Navigation, transitions et composants animés
public/images/           Photographies utilisées par le site
public/hero-video.mp4    Vidéo de présentation
```

### Un choix technique à examiner

[`ScrollStage.tsx`](src/components/ScrollStage.tsx) génère des rectangles SVG et anime leur hauteur pour révéler les images. Le composant recalcule ScrollTrigger au redimensionnement et supprime les triggers lors du démontage. C'est le point d'entrée pour examiner la gestion du cycle de vie des animations.

## Lancer en local

Prérequis : une version LTS de Node.js compatible avec Next.js 14 et npm.

```bash
git clone https://github.com/Wissko/coffeeish.git
cd coffeeish
npm ci
npm run dev
```

Ouvrir [localhost:3000](http://localhost:3000).

| Commande | Usage |
| --- | --- |
| `npm run dev` | Serveur de développement |
| `npm run lint` | Vérification ESLint |
| `npm run build` | Compilation Next.js |
| `npm start` | Servir la compilation |

## Périmètre actuel

Ce dépôt présente une réalisation web ; sa présence dans ce portfolio ne suppose pas une relation client ou un mandat officiel avec l'établissement représenté.

Le loader utilise actuellement un délai fixe. Les performances vidéo, le comportement sur mobile et le mode de réduction des animations restent à mesurer. Aucune suite de tests automatisés ni workflow CI n'est présent dans le dépôt au moment de cette documentation.
