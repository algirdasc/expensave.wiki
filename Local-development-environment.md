To setup local development environment, build docker containers:

```
docker compose -f docker-compose.development.yml up -d
```

## Enter development environment container
```
docker exec -ti expensave-dev-application-1 bash
```

## How to start developing

In order to fully start development environment, you need to start two separate console instances and run frontend & backend development servers. How to do it - follow reading.

### Start backend server

Enter development container terminal and change directory to `backend`:
```bash
cd backend/
```

Update dependencies (if needed):
```bash
composer install
```

Run backend development server:
```bash
php -S 0.0.0.0:18001 -t public config/router.php
```

### Start frontend server

Enter development container terminal and change directory to `backend`:
```bash
cd frontend/
```

Update dependencies (if needed):
```bash
npm install
```

Run frontend development server:
```bash
npm run dev
```

Open your browser at: http://localhost:18002/ui

## How to check code quality tests

If you want your PR to be accepted, your code must pass code quality checks. They are run at every PR commit, but it is better to run it locally and push only clean code. To check code quality, run following commands.

### Backend quality checks

PHPUnit tests:
```bash
vendor/bin/phpunit
```

PHPStan checks:
```bash
vendor/bin/phpstan
```

### Frontend quality checks

ESLint checks:
```bash
npm run analyze
```