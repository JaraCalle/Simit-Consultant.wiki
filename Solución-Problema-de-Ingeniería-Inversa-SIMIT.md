Cómo contexto inicial, el SIMIT como app. No expone propiamente una API pública para consumo. Por lo cual las opciones mas cómunes para consultar sus datos es pagar una API de terceros que permita generar las peticiones.

Teniendo eso en cuenta, acá surge el reto de realizar ingeniería inversa a la página [SIMIT](https://www.fcm.org.co/simit/#/estado-cuenta).

1. Ingresé a la página web y estando dentro activé el modo inspeccionar en la sección red
<img alt="inspeccionar" src="https://github.com/user-attachments/assets/e1051c36-fac5-4889-befd-010d234e7935" />

2. Analicé el tráfico que realiza la página para consultar los datos al ingresar una placa, por ejemplo "QCK77G"
<img alt="image" src="https://github.com/user-attachments/assets/c5bbaa80-aa67-4124-ac2f-ac52e979857e" />

3. Identifiqué dos endpoints que podrían ser de utilidad por el método POST
* `/consulta` Que trae todos los datos de la placa digitada
<img alt="image" src="https://github.com/user-attachments/assets/5dd9d293-7fdd-487d-8e2c-4c0f3e17bef1" />
* `/api.php` Que se encarga de resolver el captcha
<img alt="image" src="https://github.com/user-attachments/assets/9d0a51e8-953f-4fc7-9802-4de89ea7b809" />

En este punto surgió una complicación técnica, ya que si ese captcha era validado por parte del servidor, necesitaba el algoritmo de encriptación en el cliente o si no, no podría hacer nada para decifrar el captcha.

4. Así que para buscar por todos los medios posibles dicho algoritmo, volví a la pagina principal de SIMIT y recargue la página con el inspector de red abierto, para capturar absolutamente todos los paquetes entrantes y salientes. Fue así cómo luego de un largo rato leyendo los paquetes, encontré un javascript que contenía el algoritmo de hasheo para resolver el captcha.

<img alt="image" src="https://github.com/user-attachments/assets/967434e8-e47c-40f2-b4cf-ab34d3565876" />

5. Teniendo ese algoritmo ahora solo fue cuestión de traducirlo a python, copiar los headers y enviar la consulta desde mi app.

De esta forma conseguimos bypasear la validación de captcha de la página y logramos entre comillas, falsificar la firma para poder hacer consultas por HTTP!