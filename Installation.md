## Install
- MySQL
- Composer (and PHP)
- Node.js

## Steps
### Initialise Backend
1. Create DB
2. Go to api folder. Duplicate '.env-example' file and rename it to '.env'. Edit the DB config.  

3. Install modules/dependencies
```
composer install
```
4. Run database migrations
```
php artisan migrate
```

5. To start the API
```
php artisan serve --host YOUR_IP_ADDR
```

### Initialise Frontend
6. Go to innovatux-app folder. Duplicate 'ip-addr-example.js' and rename it to 'ip-addr.js'. Edit it.

7. Install modules/dependencies
```
npm install
```
8. To start the app
```
npm start
```

