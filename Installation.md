## Install
- MySQL
- Composer (and PHP)
- Node.js

## Steps
### Initialise Backend
1. Create DB
2. Go to api folder. 
```
cd api
```
Duplicate '.env-example' file and rename it to '.env'. Edit the DB config.  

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
6. Go to innovatux-app folder
```
cd ../innovatux-app
```
7. Duplicate 'ip-addr-example.js' and rename it to 'ip-addr.js'. Edit it.

8. Install modules/dependencies
```
npm install
```
9. To start the app
```
npm start
```

