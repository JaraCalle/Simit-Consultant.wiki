Primero debes clonar el repositorio o descargar el .zip a tu máquina local.

## Requisitos
1. Python 3.x
2. Node

## Backend
1. Estando dentro de la carpeta del repositorio, accede a la carpeta backend.
2. Crea un archivo llamado .env, puede ser con los siguientes datos, dentro de backend.
```
PROJECT_NAME="Simit Consultant"
VERSION="0.1.0"
API_V1_STR="/api"
POSTGRES_URL="postgresql://neondb_owner:npg_rPFx40slwmcj@ep-patient-wind-an3p0nop-pooler.c-6.us-east-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require"
SIMIT_BASE= "https://consultasimit.fcm.org.co/simit/microservices/estado-cuenta-simit/estadocuenta"
CAPTCHA_URL="https://qxcaptcha.fcm.org.co/api.php"
```

_Opcional: Puedes crear un entorno virtual con tu gestor de paquetes, ya sea conda o pip_

3. Instala los requerimientos, desde la carpeta backend ejecuta
`pip install -e .`

4. Si todo se instaló correctamente puedes correr el proyecto con el comando
`uvicorn app.main:app --reload`

## Frontend
1. Ahora debes desplazarte a la carpeta frontend desde la carpeta raíz del repositorio
2. Crea un archivo llamado .env, puede ser con los siguientes datos, dentro de frontend.
```
VITE_API_URL=http://localhost:8000/api
```
3. Estando acá ejecuta 
`npm install`
4. Por ultimo, ejecuta en terminal
`npm run dev`

------------
Ahora debes tener corriendo la API en [API](http://localhost:8000/api) y el frontend en [Front](http://localhost:5173/)