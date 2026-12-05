# Démonstration pratique : le chiffrement des bases de données
**Techniques, enjeux et limites** (module Cryptographie et sécurité des données)

Cette démonstration montre, sur une base PostgreSQL d'hôpital avec 8 patients fictifs, ce que le chiffrement protège et quelles sont ses limites.

## Prérequis
1. **Docker Desktop** : pour lancer PostgreSQL en une commande.
2. **Python 3**, puis installer les deux bibliothèques :
   ```
   pip install psycopg2-binary cryptography
   ```
3. **Wireshark** (facultatif) : pour l'étape du chiffrement en transit (TLS).

## Contenu du dépôt
| Fichier | Rôle |
|---|---|
| `docker-compose.yml` | Lance PostgreSQL 16 avec la journalisation des requêtes et TLS |
| `sql/01_sans_chiffrement.sql` | Crée la table des patients, sans chiffrement |
| `sql/02_pgcrypto.sql` | Chiffre la colonne diagnostic avec pgcrypto |
| `03_chiffrement_application.py` | Chiffrement côté application (AES-256-GCM), puis attaque par fréquence |
| `sql/04_performance.sql` | Mesure le coût du chiffrement sur les performances |
| `Chiffrement des bases de donnees.pptx` | Présentation PowerPoint |
| `Oral et commandes par slide.pdf` | Texte de l'oral et commandes de chaque slide |

## Lancement
Ouvrir Docker Desktop, puis dans PowerShell, dans le dossier du projet :
```
docker compose up -d
```
Attendre environ 10 secondes.

## Démo 1 : le disque avant et après chiffrement
```
docker exec -it demo-db psql -U admin -d hopital -f /sql/01_sans_chiffrement.sql
docker exec demo-db grep -rao -e Diabete -e Hypertension /var/lib/postgresql/data/base
docker exec -it demo-db psql -U admin -d hopital -f /sql/02_pgcrypto.sql
docker exec demo-db grep -rao -e Diabete -e Hypertension /var/lib/postgresql/data/base
```
Avant le chiffrement, les diagnostics sont lisibles directement dans les fichiers du disque. Après pgcrypto, la même recherche ne trouve plus rien.

## Démo 2 : la clé fuit dans les journaux
```
docker logs demo-db 2>&1 | Select-String MaCleSecrete
```
La clé `MaCleSecrete2026` apparaît en clair dans les journaux du serveur : la gestion des clés est le vrai point faible.

## Démo 3 : chiffrement côté application et attaque par fréquence
```
python 03_chiffrement_application.py
```
Appuyer sur Entrée entre chaque partie. L'administrateur ne voit que du chiffré, mais l'index déterministe (HMAC) laisse fuir les fréquences : un attaquant devine le diagnostic le plus courant sans connaître la clé.

## Démo 4 : le coût en performances
```
docker exec -it demo-db psql -U admin -d hopital -f /sql/04_performance.sql
```
Comparer les lignes `Time` : l'insertion et la recherche sont beaucoup plus lentes avec chiffrement.

## Étape facultative : TLS avec Wireshark
Capturer l'interface loopback avec le filtre `tcp.port == 5432`. Dans le programme Python, `sslmode="disable"` rend les requêtes lisibles ; `sslmode="require"` les chiffre.

## Arrêter la base
```
docker compose down
```

## Conclusion
Le chiffrement est nécessaire mais pas suffisant : il doit s'intégrer dans une défense en profondeur (contrôle d'accès, gestion des clés, TLS, audit, sauvegardes chiffrées).
