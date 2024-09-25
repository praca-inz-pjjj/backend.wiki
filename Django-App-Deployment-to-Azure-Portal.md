## How to deploy (our) Django app to Azure Portal in steps

### 1. Create Resource
1. Go to [Azure Portal website](https://portal.azure.com/)
2. Create new resource - Web App + Database
   * Set run environment stack to **Python 3.11**
   * Set DB type to PostgreSQL - **Flexible Server**
### 2. Set up environment variables on Azure
1. Open created Web App resource (still on Azure)
2. Then go to *Settings* -> *Environment Variables*
3. Edit *App settings* by adding this variables (Advanced edit):
```
[
  ...
  },
  {
    "name": "ALLOWED_HOSTS",
    "value": "127.0.0.1 [::1] [APP URL HERE]",
    "slotSetting": false
  },
  {
    "name": "CSRF_TRUSTED_ORIGINS",
    "value": "https://[APP URL HERE]",
    "slotSetting": false
  },
  {
    "name": "DBPORT",
    "value": "5432",
    "slotSetting": false
  },
  {
    "name": "DEBUG",
    "value": "0",
    "slotSetting": false
  },
  {
    "name": "SECRET_KEY",
    "value": "[SECRET KEY HERE]",
    "slotSetting": false
  },
  {
    "name": "SECURE_SSL_REDIRECT",
    "value": "0",
    "slotSetting": false
  },
  {
    "name": "USE_AZURE_POSTGRES",
    "value": "1",
    "slotSetting": false
  }
]
```
4. Edit *Connection strings* in same way and add:
```
[
  {
    "name": "DBHOST",
    "value": "[DBHOST HERE].postgres.database.azure.com",
    "type": "PostgreSQL",
    "slotSetting": false
  },
  {
    "name": "DBNAME",
    "value": "postgres",
    "type": "PostgreSQL",
    "slotSetting": false
  },
  {
    "name": "DBPASS",
    "value": "[PASSWORD HERE]",
    "type": "PostgreSQL",
    "slotSetting": false
  },
  {
    "name": "DBPORT",
    "value": "5432",
    "type": "PostgreSQL",
    "slotSetting": false
  },
  {
    "name": "DBUSER",
    "value": "[DBUSER HERE]",
    "type": "PostgreSQL",
    "slotSetting": false
  }
]
```
### 3. Change startup
1. Go to *Settings* -> *Configuration* (still on Azure)
2. Set *Startup Command* to `startup.sh`
3. Save changes

### 4. Add deployment from GitHub
1. Go to *Deployment* -> *Deployment Center*
2. Select *Source* to **GitHub** (CI/CD)
3. Fill up all required fields:
    * Organization: praca_inz_pjjj
    * Repository: backend
    * Branch: main
    * Authentication type: Basic authentication
4. Save
5. You can go to GitHub repository and change things like yaml file name, deployment name, etc.

### 5. Set up Healt Check (Optional)
1. Go to [Azure Portal website](https://portal.azure.com/)
2. Open *Overview* tab of your Web App
3. Go to *Health Check* and enable it
4. Set *Path* to '/health' and save
 
### 7. How to manage your app (SSH)
1. Go to [Azure Portal website](https://portal.azure.com/)
2. Go to created Web App and open *Development Tools* -> *SSH*
3. Now you can access machine where your app is running (e.g you can run `python manage.py createsuperuser`)