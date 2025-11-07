### ¿Qué montamos y por qué?
- Montamos un clúster en AWS con Kubernetes (EKS) para correr la aplicación de forma estable y escalable.
- Para que varios pods compartan archivos usamos EFS (es como una carpeta en la nube accesible desde todos los servidores).
- La base de datos principal es un RDS MySQL (Multi‑AZ) — esto significa que AWS cuida la redundancia y los backups. 


### Cómo se comportan las lecturas y escrituras
- Todas las escrituras (insertar, actualizar, borrar) van siempre al RDS — así evitamos inconsistencias.
- Las lecturas usan el RDS o sus réplicas de lectura.

### Lo que desplegamos (resumen fácil)
- Microservicios: Frontend, Auth, Catalog y Store — cada uno con al menos 2 réplicas para que no haya caídas por un solo pod.
- Mensajería: RabbitMQ para las comunicaciones asíncronas entre servicios.
- Base de datos: RDS 
- Almacenamiento compartido: EFS montado en los pods que lo necesitan.

### Pasos principales que seguimos (resumen rápido)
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

Estas pruebas se grabaron paso a paso en el video.

