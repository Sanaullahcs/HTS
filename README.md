# HTS

A hiring test system. Recruiters manage candidates and a question bank, the system generates a quiz for each candidate, and results are scored and shown as charts.

## Features

- Candidate management: create, edit, update and delete
- Question bank
- Quiz generation per candidate
- Timed test flow with answer review
- Result pages for a single candidate and across candidates

## Stack

| Part | Tech |
|:--|:--|
| Front end | Vue 3, Vuex, Vue Router, Vuetify, Chart.js, Axios |
| Back end | Laravel 10, PHP 8.1, Laravel Sanctum |

## Getting started

### Back end

```bash
cd Backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```

### Front end

```bash
cd Frontend
npm install
npm run serve    # dev server with hot reload
npm run build    # production build
```

Set `VUE_APP_BASEURL` in `Frontend/.env` to the URL of the API.

## API

| Method | Endpoint | Purpose |
|:--|:--|:--|
| GET | `/api/getcandidate` | List candidates |
| POST | `/api/createcandidate` | Create a candidate |
| GET | `/api/getcandidate/{id}/edit` | Load a candidate for editing |
| PUT | `/api/candidate/{id}/update` | Update a candidate |
| DELETE | `/api/candidate/{id}/delete` | Delete a candidate |
| GET | `/api/getquestion` | List questions |
| POST | `/api/createquestion` | Create a question |
| GET | `/api/generatequiz/{id}` | Generate a quiz for a candidate |
| POST | `/api/storequiz` | Submit a completed quiz |
| GET | `/api/testresult/{id}` | Result for one test |
| GET | `/api/testcandidate` | Candidates who have taken a test |

## Structure

| Path | Purpose |
|:--|:--|
| `Backend/app/Models` | `Candidate`, `Question`, `Test`, `CompleteTest`, `User` |
| `Backend/routes/api.php` | API routes |
| `Frontend/src/components` | Test flow and result screens |
| `Frontend/src/store` | Vuex store |
