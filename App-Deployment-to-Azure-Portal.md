## How to deploy app to Azure Portal in steps

### 1. Create Resource
1. Go to [Azure Portal website](https://portal.azure.com/).
2. Create new resource - Web App + Database
   * Set run environment stack to Python 3.11
   * Set DB type to PostgreSQL - Flexible Server
### 2. Set up env variables on Azure
1. Open created Web App resource
2. Then go to Settings -> Environment Variables
3. Edit App settings by adding this variables:
```
  },
  ...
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
  },
```