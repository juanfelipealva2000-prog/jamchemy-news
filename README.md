# Courrier de JamChemy

Messages envoyés à tous les joueurs de JamChemy, sans mise à jour de l'application.
Le jeu lit ces fichiers publiés par GitHub Pages :

- `messages.json` : le vrai courrier, vu par tous les joueurs ;
- `messages_test.json` : le courrier de test, vu seulement quand « Courrier de test » est activé dans le menu DEV.

**Toujours essayer un message dans `messages_test.json` avant de le mettre dans `messages.json`.**
Une erreur de syntaxe rend tout le fichier illisible : le jeu garde alors le dernier courrier reçu.

## Format

```json
{
  "format": 1,
  "messages": [
    {
      "id": "2026-12-merci-givre",
      "start": "2026-12-01T12:00:00Z",
      "end": "2027-01-01T12:00:00Z",
      "min_level": 1,
      "min_version": "1.0.0",
      "title": {"fr": "…", "en": "…", "es": "…", "pt_BR": "…", "de": "…", "it": "…", "tr": "…", "id": "…"},
      "body": {"fr": "…", "en": "…"},
      "reward": {
        "coins": 100,
        "bonuses": {"undo": 1, "hint": 1, "extra_jar": 1},
        "items": ["lid_driftwood"]
      }
    }
  ]
}
```

| Champ | Obligatoire | Rôle |
|---|---|---|
| `id` | oui | Identifiant unique, **jamais réutilisé** (un cadeau ne se récupère qu'une fois par identifiant). |
| `title`, `body` | oui | Titre et texte, une entrée par langue. Langue manquante : l'anglais, puis le français. |
| `start`, `end` | non | Dates de début et de fin, en heure UTC (le « Z » final). Vérifiées avec l'heure fiable du jeu. |
| `min_level` | non | Seulement les joueurs arrivés à ce niveau. |
| `min_version` | non | Seulement les joueurs qui ont au moins cette version du jeu. |
| `reward` | non | Cadeau : `coins` (pièces), `bonuses` (`undo` = Annuler, `hint` = Indice, `extra_jar` = Pot en plus), `items` (identifiants d'objets de la boutique). Un objet déjà possédé n'est pas donné en double. |

Les messages s'affichent du plus récent (`start`) au plus ancien. Une fois `end` passé, un message disparaît du jeu.

## Politique de confidentialité

`privacy.html` : politique de confidentialité du jeu (français et anglais), publiée à
https://juanfelipealva2000-prog.github.io/jamchemy-news/privacy.html — c'est l'adresse à
donner dans la Play Console et dans les réglages du jeu. Date de mise à jour en haut de
chaque langue, à changer à chaque modification.

## Réglages à distance (`config.json`)

Le jeu lit `config.json` au lancement et au retour dans le jeu (au plus toutes les
5 minutes), et garde la dernière version sur le téléphone. Une valeur absente, mal
écrite ou hors des bornes est ignorée : le jeu garde alors sa valeur par défaut.

| Réglage | Rôle | Par défaut | Bornes |
|---|---|---|---|
| `interstitial_from_level` | première pub entre niveaux après ce niveau | 12 | 1 à 1000 |
| `interstitial_every` | une pub tous les N niveaux gagnés | 3 | 1 à 20 |
| `interstitial_gap_seconds` | écart minimal entre deux pubs (secondes) | 180 | 30 à 3600 |
| `rewarded_bonus_per_day` | vidéos de bonus par jour | 5 | 0 à 20 |
| `tester_menu` | 1 = ligne « Testeur : aller au niveau » dans les réglages (test fermé ; remettre à 0 avant la mise en production) | 0 | 0 à 1 |

Garder `"format": 1`. Vérifier le JSON avant de publier (une virgule en trop rend le
fichier illisible, et le jeu l'ignore entièrement).
