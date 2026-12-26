# Ticketd

Plateforme de tickets d'assistance en français, faite avec Django. Un utilisateur ouvre un ticket, un technicien le prend en charge, et la discussion se fait dans le ticket.

![L'espace technicien](docs/apercu.jpg)

## Fonctionnalités

- Création, recherche et suivi de tickets, avec trois priorités
- Discussion dans chaque ticket, avec une étiquette quand une réponse est arrivée
- Attribution et réattribution aux techniciens
- Statistiques par statut, par technicien et dans le temps
- Un espace par rôle, avec les groupes de Django

![La vie d'un ticket : nouveau, en cours, résolu, puis statistiques](docs/schema.jpg)

| Rôle | Ce qu'il fait |
|---|---|
| Utilisateur | Ouvre des tickets et répond aux techniciens |
| Technicien | S'attribue des tickets, répond, clôture et consulte les statistiques |
| Administrateur | Gère les comptes, et peut faire tout ce que fait un technicien |

## Essayer en local

Il faut Python 3.10 ou plus récent.

```bash
git clone https://github.com/Projet-Ticketing/Django-Ticketing.git
cd Django-Ticketing
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
python manage.py makemigrations tickets
python manage.py migrate
python manage.py peuplement_demo
python manage.py runserver
```

Le site est ensuite sur http://127.0.0.1:8000.

La commande `peuplement_demo` crée de faux tickets et ces comptes :

| Rôle | Identifiant | Mot de passe |
|---|---|---|
| Administrateur | `admin` | `admin` |
| Technicien | `tech1` | `test1234` |
| Utilisateur | `client1` | `test1234` |

> [!WARNING]
> Ces comptes servent uniquement à tester en local. La commande efface aussi les tickets et les utilisateurs existants : ne pas la lancer sur un vrai site.

![La page de statistiques](docs/statistiques.jpg)

## Ajouter un technicien

1. Créer un compte administrateur avec `python manage.py createsuperuser`, si ce n'est pas déjà fait.
2. Ouvrir http://127.0.0.1:8000/admin et créer l'utilisateur.
3. L'ajouter au groupe **Technicien** et le retirer du groupe **Utilisateur**.

## Organisation

| Dossier | Contenu |
|---|---|
| `tickets/` | Modèles, vues, formulaires et pages |
| `tickets/management/commands/` | Commande `peuplement_demo` |
| `plateforme_ticketing/` | Configuration Django |

Technologies : Django 5.2, SQLite, Bootstrap 5.3 et Chart.js.

## Auteurs

Kylian Ascoet et Sacha Veillon Rodrigues, BUT Réseaux et Télécommunications. Projet fictif, à but pédagogique.
