Build from the Docker Compose stack by running following command inside the project directory:

```bash
docker compose up -d
```

## Environment variables

- `TZ` - Your time zone. Full list can be found [here](https://www.php.net/manual/en/timezones.php).
- `DATABASE_URL` - In case you want to use external MySQL/MariaDB, you can provide custom DSN for DB connection.
- `LOCALE` - Locale used for date and number formatting. Full list can be found [here](https://unpkg.com/browse/@angular/common@17.3.3/locales/).
- `REGISTRATION_DISABLED=yes/no` - Disable new user registration