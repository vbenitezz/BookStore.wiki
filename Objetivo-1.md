**Despliegue de la aplicación monolítica BookStore en AWS**
## Descripción general
El objetivo consistió en desplegar la aplicación monolítica BookStore en dos máquinas virtuales (EC2) dentro de Amazon Web Services (AWS), siguiendo una arquitectura de dos capas:

* **Capa 1 – Aplicación web (bookstore-app):** Contiene el servicio Flask ejecutándose en Docker, con NGINX actuando como proxy inverso y servidor web.

* **Capa 2 – Base de datos (bookstore-db):** Contiene un servicio MySQL 8 aislado en una instancia EC2 independiente.

Adicionalmente, se configuró un dominio propio (_bookstore-monolith.duckdns.org_), un certificado SSL, y se implementó NGINX para servir la aplicación de forma segura bajo HTTPS.

## Evidencias del despliegue
### Evidencia 1. Instancias EC2 en AWS:
**Descripción:** Vista general en la consola de AWS donde se observan las dos instancias EC2 creadas:
* bookstore-app (Flask + NGINX).
* bookstore-db (MySQL 8).
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/841dfade-3cdd-47be-9965-b59ad6e0d99c" />

### Evidencia 2. Contenedor Docker activo en la instancia de la aplicación:
**Descripción:** Comando ejecutado (docker ps) en la VM de la aplicación (bookstore-app) mostrando el contenedor Flask corriendo dentro de Docker en el puerto 8000.
    
<img width="1307" height="52" alt="image" src="https://github.com/user-attachments/assets/7caf47e2-f771-472f-8ffb-3e379efea9c0" />

### Evidencia 3. Contenedor Docker activo en la instancia de base de datos:
**Descripción:** Comando ejecutado (docker ps) en la VM de la base de datos (bookstore-db) donde se observa el servicio MySQL 8 ejecutándose en Docker.
    
<img width="1365" height="68" alt="image" src="https://github.com/user-attachments/assets/0fff2295-3e58-48ec-8abc-3bd386c7cd95" />

### Evidencia 4. NGINX
**Descripción:** Verificación del estado de NGINX dentro de la instancia bookstore-app, confirmando que está activo y ejecutándose.
    
<img width="675" height="64" alt="image" src="https://github.com/user-attachments/assets/3f43983d-978d-4c4d-bce4-46c9591a7ce6" />

### Evidencia 5. Certificado SSL
**Descripción:** Certificado autofirmado creado con OpenSSL y configurado en NGINX.
    
**Desde consola:**
    
<img width="998" height="84" alt="image" src="https://github.com/user-attachments/assets/0b881936-f138-4448-a2b4-1fb151706195" />
    
**Desde el navegador:**
    
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/61b53d59-0475-41a2-9ae7-56a122a3528f" />



