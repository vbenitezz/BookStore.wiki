### ¿Qué montamos y por qué?
- Montamos un clúster en AWS con Kubernetes (EKS) para correr la aplicación de forma estable y escalable.
- Para que varios pods compartan archivos usamos EFS (es como una carpeta en la nube accesible desde todos los servidores).
- La base de datos principal es un RDS MySQL (Multi‑AZ) — esto significa que AWS cuida la redundancia y los backups. 


### Cómo se comportan las lecturas y escrituras
- Todas las escrituras (insertar, actualizar, borrar) van siempre al RDS — así evitamos inconsistencias.
- Las lecturas usan el RDS o sus réplicas de lectura.

### Lo que desplegamos
- Microservicios: Frontend, Auth, Catalog y Store — cada uno con al menos 2 réplicas para que no haya caídas por un solo pod.
- Mensajería: RabbitMQ para las comunicaciones asíncronas entre servicios.
- Base de datos: RDS 
- Almacenamiento compartido: EFS montado en los pods que lo necesitan.

### Pasos principales que seguimos
1. Creamos la red y el clúster en AWS (VPC, subredes, EKS).
2. Provisionamos RDS MySQL (Multi‑AZ) y su réplica de lectura.
3. Instalamos el driver de EFS en Kubernetes y configuramos los volúmenes compartidos.
4. Construimos y subimos las imágenes de los microservicios, y los desplegamos con deployments, servicios y escalado automático.

### Pruebas realizadas
En el video mostramos pruebas sencillas y reproducibles para verificar que todo estaba funcionando:

- Ver estado de pods

	kubectl get pods -n bookstore

	Qué observar: todos los pods relevantes (frontend, auth, catalog, store, rabbitmq) en STATUS `Running`.

- Acceder a la app vía LoadBalancer

	kubectl get svc frontend -n bookstore
	Abrir en navegador: http://<EXTERNAL-IP>:5000

	Qué observar: la interfaz de BookStore carga (home, catálogo, login).

- Revisar EFS y PVC

	kubectl get pvc -n bookstore
	kubectl describe pvc efs-pvc -n bookstore

	Qué observar: el PVC `efs-pvc` está `Bound`, `StorageClass: efs-sc`, `Access Modes: RWX`.

- Comprobar HPA y métricas

	kubectl get hpa -n bookstore
	kubectl top pods -n bookstore  # si metrics-server está instalado

	Qué observar: el HPA muestra target de CPU y réplicas dentro del rango configurado; `kubectl top` muestra consumo por pod.

- Prueba de resiliencia (eliminar un pod y observar recreación)

	kubectl delete pod <FRONTEND_POD_NAME> -n bookstore
	kubectl get pods -n bookstore -w

	Qué observar: Kubernetes crea un nuevo pod para mantener el número deseado de réplicas; la app sigue disponible.

**Estas pruebas se grabaron paso a paso en el video.**

## Algunas evidencias
<img width="1911" height="834" alt="Captura de pantalla 2025-11-02 103718" src="https://github.com/user-attachments/assets/098cd73a-0b93-4d8a-b9bc-8ced63c5a039" />
<img width="1914" height="651" alt="Captura de pantalla 2025-11-02 105411" src="https://github.com/user-attachments/assets/064112d5-87ca-40b8-b7f4-faf59f1618d7" />
<img width="1916" height="346" alt="Captura de pantalla 2025-11-03 193045" src="https://github.com/user-attachments/assets/8ee8df4c-6982-4ede-a2a0-6c64f65c3aa0" />
<img width="1919" height="646" alt="Captura de pantalla 2025-11-03 193035" src="https://github.com/user-attachments/assets/f5d725aa-97ec-42fe-bf60-5efce229a89c" />
