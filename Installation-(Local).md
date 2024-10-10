## Programs to INSTALL on Laptop/Desktop
* Install MySQL (MySQL Workbench optional)

[MySQL](https://dev.mysql.com/downloads/installer/)

[MySQL Workbench](https://dev.mysql.com/downloads/workbench/)

* If PHP is not installed, install PHP before Composer**

[PHP](https://www.php.net/downloads.php) 

[Composer](https://getcomposer.org/download/)

* Install Node.js

[Node.js](https://nodejs.org/en)

* VS Code (if needed)

[Visual Studio](https://code.visualstudio.com/)

## Programs to INSTALL on Mobile device
* Install Expo Go

[IOS](https://itunes.apple.com/app/apple-store/id982107779)

[Android](https://play.google.com/store/apps/details?id=host.exp.exponent&referrer=www)

## Steps
### Initialise Backend (All steps in backend to be done in API)
1. Set up MySQL -> Create a schema.

2. Go to api folder. Duplicate '.env-example' file and rename it to '.env'. 
 
```
cd {file_path}/innovatux/api
```
3. Edit the DB config in the .env file (DB_DATABASE, DB_USERNAME, DB_PASSWORD). 
4. Install modules/dependencies
```
composer install
```
5. Run database migrations
```
php artisan migrate
```

6. To start the API
```
php artisan serve --host YOUR_IP_ADDR
```

### Initialise Frontend (all steps for front end to be done in innovatux-app)
1. Go to innovatux-app folder. Duplicate 'ip-addr-example.js' and rename it to 'ip-addr.js'. 
```
cd ../innovatux/innovatux-app
```
2. Change the IP address in ip-addr.js to your IP address.
3. Install modules/dependencies
```
npm install
```
4. To start the frontend
```
npm start
```
5. Scan the QR Code generated (Ensure that your mobile device is on the same network)
