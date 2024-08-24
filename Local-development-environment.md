To setup local development environment, build docker containers:

```
docker compose -f docker-compose.development.yml up -d
```

## Enter development environment container
```
docker exec -ti expensave-dev-application-1 bash
```

### Start backend server

Enter development container terminal and run following commands:

```
cd backend/
composer install
php -S 0.0.0.0:18001 -t public config/router.php
```

### Start frontend server

Enter development container terminal and run following commands:

```
cd frontend/
npm install
npm run dev
```

Open your browser at: http://localhost:18002/ui