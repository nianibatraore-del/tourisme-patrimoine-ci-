# Tourisme et patrimoine culturel de Côte d'Ivoire

Projet du Groupe 3 (Licence Informatique, Université Nangui Abrogoua, cours de Programmation WEB) :
un site qui regroupe les sites touristiques de Côte d'Ivoire avec leurs horaires, la présence de
guides et le coût des visites, ainsi que les pagnes traditionnels, masques, danses, festivals,
hôtels (prix de la nuitée) et prestataires.

Stack : Django 6.1 + Django REST Framework + **MySQL / MariaDB**.

## Versions requises

- **MariaDB 10.11 ou plus**, ou **MySQL 8.4 ou plus** (minimum exigé par Django 6.1).
  Attention : XAMPP fournit souvent MariaDB 10.4, trop ancien pour Django 6.1.
  Vérifier avec `SELECT VERSION();`.
- Python 3.12 ou plus.

## Installation

1. Créer la base et charger le script (dans un terminal, ou dans phpMyAdmin onglet « Importer ») :

   ```
   mysql -u root -p -e "CREATE DATABASE tourisme_patrimoine_ci CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   mysql -u root -p tourisme_patrimoine_ci < tourisme_patrimoine_ci_mysql_mariadb.sql
   ```

   Le script peut être relancé : il supprime et recrée les tables du projet.

2. Créer l'environnement Python et installer les dépendances :

   ```
   python -m venv venv
   venv\Scripts\activate        # Windows (Linux/macOS : source venv/bin/activate)
   pip install -r requirements.txt
   ```

3. Définir le mot de passe MySQL s'il y en a un (il n'est pas dans le code) :

   ```
   set DB_PASSWORD=ton_mot_de_passe          # Windows (cmd)
   $env:DB_PASSWORD="ton_mot_de_passe"       # Windows (PowerShell)
   export DB_PASSWORD=ton_mot_de_passe       # Linux/macOS
   ```

   Variables facultatives : `DB_USER` (défaut `root`), `DB_HOST` (`127.0.0.1`), `DB_PORT` (`3306`),
   `DB_NAME` (`tourisme_patrimoine_ci`).

4. Lancer le serveur :

   ```
   python manage.py migrate
   python manage.py runserver
   ```

   Puis ouvrir http://127.0.0.1:8000/api/sites/

## API

Toutes les adresses sont sous `/api/` : `zones/`, `sites/`, `activites/`, `aires-culturelles/`,
`peuples/`, `expressions-culturelles/`, `pagnes/`, `festivals/`, `unesco/`, `hebergements/`, `guides/`.

Exemples de filtres :

- `/api/sites/?guide_obligatoire=true`
- `/api/sites/?zone=1&q=musée`
- `/api/hebergements/?zone=29&prix_max=20000&type=Hôtel`
- `/api/pagnes/?zone=17`

Les tables sont gérées par le script SQL (`managed = False` dans `models.py`).

## Fichiers SQL

- `tourisme_patrimoine_ci_mysql_mariadb.sql` : **la base officielle** (MySQL / MariaDB).
- `ancienne_version_postgresql.sql` : ancienne version PostgreSQL, gardée pour mémoire.
