# Tarif Klè

Assistant pour importateurs et transitaires haïtiens qui vérifient leur dossier d'import **avant** la douane.

## Problème

Préparer un dossier d'import en Haïti, c'est jongler entre les pièces exigées, le classement tarifaire, les droits et taxes et des règles qui changent. Une pièce manquante ou une estimation fausse, et la marchandise reste bloquée au port : frais de magasinage, retards, pertes.

## Promesse

Avant de passer à la douane, savoir en quelques minutes :
- si le dossier est complet (checklist des pièces) ;
- quelle estimation indicative des droits et taxes prévoir ;
- pourquoi, avec la source officielle à vérifier.

## Démo

_À venir._

## Stack

- **Agent Copilot Studio** : explications et vérification guidée du dossier.
- **PWA hors ligne** (`app/`) : fonctionne sans connexion une fois chargée.
- **Base gratuite** : stockage des données sans coût (à choisir).

## Structure

```
tarif-kle/
├── README.md
├── ROADMAP.md
├── PITCH.md
├── docs/
│   ├── brief-une-page.md
│   └── fiche-source-connaissances.md
├── app/            # PWA minimale statique
└── agent/
    ├── instructions.md
    └── tests/cas-de-test.md
```

## Notions du livre appliquées

_Building No-Code AI Agents_, Huntingford et Rice, Packt, 2026. À compléter chapitre par chapitre.

| Chapitre | Notions | Application dans Tarif Klè |
|---|---|---|
| Ch.1 | 1-5 | |
| Ch.2 | 6-11 | |
| Ch.3 | 12-17 | |
| Ch.4 | 18-24 | |
| Ch.5 | 25-32 | |
| Ch.6 | 33-39 | |
| Ch.7 | 40-48 | |
| Ch.8 | 49-56 | |
| Ch.9 | 57-63 | |
| Ch.10 | 64-72 | |

## Avertissement

Tarif Klè fournit une **estimation indicative, non contractuelle**. Elle ne remplace ni l'avis d'un commissionnaire en douane agréé ni la décision de l'Administration Générale des Douanes. **Vérifiez toujours les sources officielles** (tarif douanier, textes en vigueur) avant toute déclaration.
