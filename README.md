# FightTrack

![Angular](https://img.shields.io/badge/Angular-18-DD0031?logo=angular&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/DRF-JWT-A30000)

A sparring matchmaking and rating app for combat sports. Fighters register, build a profile, find opponents, send sparring challenges, accept or decline them, record results with feedback, and climb a rating leaderboard.

This was a team project for the Web Development course at Kazakh-British Technical University, built by Miras Ibrayev, Anuar Ibrashov and Zhumagali Yelgeldi. Every member worked on both the frontend and the backend.

**Stack:** Angular 18 (TypeScript, HttpClient) · Django 4.2 + Django REST Framework · SimpleJWT auth · SQLite · Postman collection for the API.

## Quick start

```bash
# backend
cd elgeldiProject/fighttrack/backend
pip install -r requirements.txt
python manage.py migrate && python manage.py seed_demo && python manage.py runserver

# frontend (new terminal)
cd elgeldiProject/fighttrack/frontend
npm install && npm start
```

Full documentation, including demo accounts, the API endpoints and requirements coverage, is in [`elgeldiProject/fighttrack/README.md`](elgeldiProject/fighttrack/README.md).
