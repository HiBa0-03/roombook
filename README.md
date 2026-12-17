

\# RoomBook



Application de gestion et consultation des salles.



\## Technologies

\- Flask

\- PostgreSQL

\- Redis

\- Nginx

\- Docker Compose

\- Adminer



\## Lancement



1\. Copier `.env.example` vers `.env`.

2\. Configurer les variables d'environnement.

3\. Lancer :



```bash

docker compose up -d --build

```



\## Accès



\- API : http://localhost:8001/salles

\- Santé : http://localhost:8001/sante

\- Adminer : http://localhost:8089 (profil outils)



\## Services



\- proxy : reverse proxy Nginx

\- api : API Flask

\- db : base PostgreSQL

\- cache : Redis

\- adminer : interface d'administration PostgreSQL



