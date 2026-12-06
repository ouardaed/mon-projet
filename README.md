# PowerFleet — gestion des interventions GPS

PowerFleet est un projet pédagogique complet : une interface React française, une API Express documentée avec Swagger et une base MySQL. Il permet de gérer le cycle de vie d'une intervention GPS, de la planification à la clôture avec compte rendu.

## Démarrage en une commande

```bash
cp .env.example .env
docker compose up --build
```

| Service | Adresse |
| --- | --- |
| Interface web | [http://localhost:5173](http://localhost:5173) |
| Swagger / API | [http://localhost:3000/api/docs/](http://localhost:3000/api/docs/) |
| Santé API | [http://localhost:3000/api/health](http://localhost:3000/api/health) |
| MySQL depuis l'hôte | `localhost:3307` |

Les migrations et les données de démonstration sont appliquées au démarrage de l'API. Utilisez `support@powerfleet.test` / `PowerFleet123!` pour découvrir l'application.

## Installation locale sans Docker (XAMPP, MAMP, MySQL…)

Ce parcours est fait pour une première installation. Il fonctionne avec le MySQL de XAMPP, MAMP, MySQL Community Server ou un serveur MySQL déjà installé.

1. Installez Node.js récent (version 22 ou supérieure) et vérifiez `node --version` puis `npm --version`.
2. Démarrez **MySQL** dans XAMPP/MAMP, ou démarrez votre service MySQL habituel. Apache n'est pas nécessaire pour ce projet.
3. Créez une base nommée `powerfleet` et un utilisateur applicatif. Avec le terminal MySQL ou l'onglet SQL de phpMyAdmin/Workbench, exécutez :

```sql
CREATE DATABASE powerfleet CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'powerfleet'@'localhost' IDENTIFIED BY 'powerfleet_password';
GRANT ALL PRIVILEGES ON powerfleet.* TO 'powerfleet'@'localhost';
FLUSH PRIVILEGES;
```

4. Installez les dépendances et configurez l'API :

```bash
npm install --legacy-peer-deps
cp api/.env.example api/.env
```

Dans `api/.env`, utilisez l'URL qui correspond à votre MySQL local. Le port de XAMPP/MySQL est généralement `3306` :

```dotenv
DATABASE_URL=mysql://powerfleet:powerfleet_password@localhost:3306/powerfleet
JWT_SECRET=un-secret-local-long-et-unique
PORT=3000
CORS_ORIGIN=http://localhost:5173
```

5. Créez les tables, chargez la démo, puis démarrez l'API dans un premier terminal :

```bash
npm run db:migrate
npm run db:seed
npm run dev:api
```

6. Dans un second terminal, démarrez l'interface avec l'adresse de l'API :

```bash
VITE_API_URL=http://localhost:3000/api npm run dev:web
```

7. Ouvrez `http://localhost:5173`, puis connectez-vous avec `support@powerfleet.test` / `PowerFleet123!`.

Le seeder réinitialise les données de démonstration à chaque exécution : ne le relancez pas si vous souhaitez conserver vos propres enregistrements. Les instructions détaillées, y compris les solutions aux erreurs fréquentes, sont dans [api/README.md](api/README.md) et [web/README.md](web/README.md).

## Lire la bonne documentation

- [Guide complet de l'API](api/README.md) : architecture Express, MySQL, Drizzle, Swagger, authentification, rôles, seeder, commandes et exemples `curl`.
- [Guide complet de l'interface web](web/README.md) : React, shadcn/ui, tableaux, tiroirs de formulaire, rôles, structure, commandes et dépannage.

## Organisation du dépôt

```text
.
├── api/                 # API Express/TypeScript et migrations MySQL
├── web/                 # application React/Vite/Tailwind/shadcn
├── docs/plans/          # décisions de conception et plan de réalisation
├── docker-compose.yml   # MySQL + API + interface web
└── .env.example         # variables Docker à copier dans .env
```

## Commandes racine

```bash
npm install --legacy-peer-deps
npm run build       # construit API puis web
npm run lint        # vérifie les deux projets
npm run test        # lance les tests API et web
npm run db:migrate  # applique les migrations MySQL
npm run db:seed     # charge les données de démonstration
```

Pour arrêter les services Docker : `docker compose down`. Cette commande conserve les données MySQL dans le volume `mysql_data`. Pour repartir avec une base vide, exécutez `docker compose down -v` : cette dernière commande supprime les données locales.
