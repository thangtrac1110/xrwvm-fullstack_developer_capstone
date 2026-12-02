# xrwvm-fullstack_developer_capstone

## Project name: Cars Dealership – Full-Stack Developer Capstone

Cars Dealership is a national car retailer in the U.S. This web application lets users:

- Browse all dealership branches, or filter them by state
- View a dealer's details and its customer reviews
- Register, log in and log out
- Post a review for a dealer (logged-in users), with sentiment analysis of the review text

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, HTML, CSS, Bootstrap |
| Backend | Django (Python), SQLite for users and car makes/models |
| Dealers and reviews API | Node.js / Express with MongoDB (Docker) |
| Sentiment analyzer | Flask microservice deployed on IBM Cloud Code Engine |
| CI/CD | GitHub Actions (Python and JavaScript linting) |
| Deployment | Docker, Kubernetes, IBM Cloud Code Engine |

## Repository structure

```
server/
├── djangoapp/          # Django app: views, models, REST API, sentiment proxy
├── djangoproj/         # Django project settings and URLs
├── database/           # Node.js/Express + MongoDB dealer and review service
├── frontend/           # React app and static pages (About, Contact)
├── manage.py
└── deployment.yaml     # Kubernetes deployment
```

## Running locally

```bash
# 1. Dealers and reviews API
cd server/database
docker build . -t nodeapp
docker-compose up

# 2. React frontend
cd server/frontend
npm install
npm run build

# 3. Django backend
cd server
pip install -r requirements.txt
python3 manage.py makemigrations
python3 manage.py migrate
python3 manage.py runserver
```
