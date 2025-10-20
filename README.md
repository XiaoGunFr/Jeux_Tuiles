# Jeux de Tuiles

Projet de Programmation Orientée Objet implémentant deux jeux de tuiles : Dominos et Carcassonne.

## Jeux disponibles

### Dominos
- Placement de tuiles avec contraintes de correspondance
- Mode graphique et terminal
- Plateau 10x10

### Carcassonne
- Placement stratégique de tuiles
- Système de pions par joueur
- Mode 2 à 4 joueurs
- Rotation des tuiles
- Vérification automatique des placements valides

## Prérequis

- Java JDK 8 ou supérieur

## Installation et lancement

```bash
cd src/main/java
javac gui/*.java
java gui.Main
```

## Utilisation

1. Au lancement, un menu s'affiche
2. Choisissez votre jeu (Dominos ou Carcassonne)
3. Sélectionnez le nombre de joueurs (Carcassonne uniquement)
4. Suivez les instructions à l'écran

### Contrôles Dominos
- **Rotation** : Boutons gauche/droite
- **Placement** : Clic sur une case puis Valider
- **Passer** : Bouton Skip

### Contrôles Carcassonne
- **Rotation** : Boutons dans la fenêtre d'édition
- **Placement** : Clic sur un emplacement disponible puis Valider
- **Pions** : Sélection après placement de la tuile
- **Repiocher** : Renvoie la tuile dans le sac

## Structure du projet

```
src/main/java/
├── gui/                    # Interfaces graphiques
│   ├── Main.java
│   ├── Menu.java
│   ├── dominos/           # Interface Dominos
│   └── carcassonne/       # Interface Carcassonne
├── model/                 # Logique métier
│   ├── dominos/          # Règles Dominos
│   └── carcassonne/      # Règles Carcassonne
│       ├── Piece/        # Gestion des tuiles
│       ├── Pion/         # Gestion des joueurs
│       └── Plateau/      # Logique de jeu
└── resources/            # Assets (images)
```

## Auteurs

Voir [AUTHORS.md](AUTHORS.md)

## Licence

MIT License - Voir [LICENSE](LICENSE)