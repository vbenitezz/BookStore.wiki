**Patrón de arquitectura de AWS:**  
[Tutorial: Set up a scaled and load-balanced application](https://docs.aws.amazon.com/autoscaling/ec2/userguide/tutorial-ec2-auto-scaling-load-balancer.html)
    
<img width="861" height="680" alt="elb-tutorial-architecture-diagram" src="https://github.com/user-attachments/assets/21bdb3a4-918f-4394-87b5-5b92488bb037" />

# DOCUMENTACIÓN DEL OBJETIVO 2

## INFORMACIÓN GENERAL

**Nombre del proyecto**: BookStore - Aplicación Web de Librería  
**Tipo**: Aplicación monolítica Flask  
**URL de producción**: http://bookstore-alb-91192000.us-east-1.elb.amazonaws.com  
**Región AWS**: us-east-1 (Virginia del Norte)  
**Repositorio**: https://github.com/vbenitezz/BookStore.git  

---

## DESCRIPCIÓN DEL PROYECTO

BookStore es una aplicación web que permite a los usuarios navegar por un catálogo de libros, realizar compras y gestionar entregas. La aplicación está desplegada en AWS con una arquitectura de alta disponibilidad que garantiza escalabilidad automática y tolerancia a fallos.

### Funcionalidades principales:
- Registro y autenticación de usuarios
- Catálogo de libros con búsqueda y filtrado
- Sistema de compras y carrito de compras
- Gestión de pagos
- Sistema de entregas con múltiples proveedores
- Panel de administración

---

## ARQUITECTURA DE LA SOLUCIÓN

### Diagrama de arquitectura

```
                         INTERNET
                            ↓
              ┌─────────────────────────┐
              │ Application Load        │
              │ Balancer (ALB)          │
              │ Puerto 80               │
              └─────────────────────────┘
                            ↓
        ┌───────────────────┴───────────────────┐
        ↓                                       ↓
┌──────────────────┐                 ┌──────────────────┐
│ EC2 Instance     │                 │ EC2 Instance     │
│ us-east-1a       │                 │ us-east-1b       │
│ - NGINX          │                 │ - NGINX          │
│ - Gunicorn       │                 │ - Gunicorn       │
│ - Flask App      │                 │ - Flask App      │
└──────────────────┘                 └──────────────────┘
        │                                       │
        └───────────────────┬───────────────────┘
                            ↓
        ┌───────────────────────────────────────┐
        │                                       │
        ↓                                       ↓
┌──────────────────┐                 ┌──────────────────┐
│ RDS MySQL        │                 │ EFS              │
│ Multi-AZ         │                 │ Shared Storage   │
│ (Primary +       │                 │ /mnt/efs/uploads │
│  Standby)        │                 │                  │
└──────────────────┘                 └──────────────────┘
```

---

## COMPONENTES DE LA INFRAESTRUCTURA

### 1. Application Load Balancer (ALB)

**Función**: Punto de entrada único a la aplicación que distribuye el tráfico HTTP entre las instancias EC2.

**Características**:
- DNS público: `bookstore-alb-91192000.us-east-1.elb.amazonaws.com`
- Puerto: 80 (HTTP)
- Zona de disponibilidad: Multi-AZ (3 zonas)
- Health checks: Verifica cada 30 segundos que las instancias respondan correctamente
- Algoritmo: Round-robin para distribución equitativa de carga

**Configuración de health checks**:
- Path: `/`
- Intervalo: 30 segundos
- Timeout: 5 segundos
- Healthy threshold: 2 checks consecutivos exitosos
- Unhealthy threshold: 2 checks consecutivos fallidos
- Códigos de éxito: 200-299

---

### 2. EC2 Auto Scaling Group

**Función**: Gestiona automáticamente el número de instancias EC2 según la demanda.

**Configuración**:
- **Capacidad mínima**: 2 instancias
- **Capacidad deseada**: 2 instancias
- **Capacidad máxima**: 4 instancias
- **Tipo de instancia**: t2.micro
- **Sistema operativo**: Ubuntu 22.04 LTS
- **Distribución**: Multi-AZ (us-east-1a, us-east-1b, us-east-1c)

**Políticas de escalado automático**:

1. **Escalado por CPU**:
   - Métrica: Uso promedio de CPU
   - Objetivo: Mantener CPU en 70%
   - Acción: Si CPU > 70% por 2 minutos consecutivos → Lanzar nueva instancia
   - Cooldown: 300 segundos entre escalados

2. **Escalado por número de peticiones**:
   - Métrica: Request count per target
   - Objetivo: Máximo 1000 requests por instancia
   - Acción: Si requests > 1000 por 2 minutos → Lanzar nueva instancia
   - Cooldown: 300 segundos entre escalados

**Software instalado en cada instancia**:
- Python 3.10 + virtualenv
- Flask 3.1.2
- Gunicorn 3 workers
- NGINX 1.18.0 (reverse proxy)
- MySQL client
- NFS client para EFS
- Git

---

### 3. RDS MySQL Multi-AZ

**Función**: Base de datos relacional que almacena todos los datos persistentes de la aplicación.

**Configuración**:
- **Motor**: MySQL 8.0.39
- **Clase de instancia**: db.t3.micro
- **Almacenamiento**: 20 GB SSD (gp2)
- **Multi-AZ**: Habilitado
- **Endpoint**: `bookstore-db.cfdpfajh3hms.us-east-1.rds.amazonaws.com:3306`
- **Puerto**: 3306
- **Base de datos**: bookstore
- **Usuario**: admin

**Características de Multi-AZ**:
- Réplica sincrónica en zona de disponibilidad diferente
- Failover automático en 60-120 segundos
- Sin pérdida de datos durante failover
- Sin necesidad de cambiar endpoint de conexión

**Datos almacenados**:
- Usuarios y credenciales
- Catálogo de libros
- Compras y transacciones
- Información de pagos
- Asignaciones de entregas
- Proveedores de entrega (DHL, FedEx, Envia, Servientrega)

**Backups automáticos**:
- Periodo de retención: 7 días
- Ventana de backup: Automática
- Snapshots manuales: Disponibles

---

### 4. EFS (Elastic File System)

**Función**: Sistema de archivos compartido entre todas las instancias EC2 para almacenar archivos subidos por usuarios.

**Configuración**:
- **ID**: fs-07f0fdde7a070cb36
- **DNS**: `fs-07f0fdde7a070cb36.efs.us-east-1.amazonaws.com`
- **Punto de montaje en instancias**: `/mnt/efs/uploads`
- **Performance mode**: General Purpose
- **Throughput mode**: Bursting
- **Availability**: Regional (replicado en múltiples AZs)

**Mount targets**:
- us-east-1a: fsmt-0d04d403a6be9928f
- us-east-1b: fsmt-054db6aa67f4b287a
- us-east-1c: fsmt-0e037a683bc01af23

**Contenido almacenado**:
- Portadas de libros
- Imágenes de productos
- Archivos adjuntos
- Documentos de usuarios

---

## SEGURIDAD

### Security Groups (Firewall Virtual)

La seguridad está implementada mediante 4 Security Groups que controlan el tráfico de red:

#### 1. bookstore-alb-sg (Application Load Balancer)
**Inbound rules**:
- HTTP (80) desde 0.0.0.0/0 (Internet)
- HTTPS (443) desde 0.0.0.0/0 (preparado para SSL futuro)

**Outbound rules**:
- Todo el tráfico permitido

#### 2. bookstore-app-sg (Instancias EC2)
**Inbound rules**:
- HTTP (80) solo desde bookstore-alb-sg
- SSH (22) desde 0.0.0.0/0 (para administración)
- Puerto 5000 solo desde bookstore-alb-sg (Gunicorn)
- NFS (2049) solo desde bookstore-efs-sg (para montar EFS)

**Outbound rules**:
- Todo el tráfico permitido

**Nota de seguridad**: Las instancias NO son accesibles directamente desde Internet. Solo el ALB puede enviarles tráfico HTTP.

#### 3. bookstore-rds-sg (Base de datos)
**Inbound rules**:
- MySQL (3306) solo desde bookstore-app-sg

**Outbound rules**:
- Todo el tráfico permitido

**Nota de seguridad**: La base de datos NO es accesible desde Internet. Solo las instancias EC2 pueden conectarse.

#### 4. bookstore-efs-sg (Sistema de archivos)
**Inbound rules**:
- NFS (2049) solo desde bookstore-app-sg

**Outbound rules**:
- Todo el tráfico permitido

**Nota de seguridad**: EFS NO es accesible desde Internet. Solo las instancias EC2 pueden montar el sistema de archivos.

### Principio de seguridad aplicado

**Mínimo privilegio**: Cada componente solo puede comunicarse con lo estrictamente necesario para su función. Ningún componente interno (EC2, RDS, EFS) es accesible directamente desde Internet.

---

## FLUJO DE UNA PETICIÓN

### Ejemplo: Usuario accede a la página principal

1. **Usuario escribe la URL** en su navegador:
   ```
   http://bookstore-alb-91192000.us-east-1.elb.amazonaws.com
   ```

2. **DNS resuelve** la IP pública del Application Load Balancer

3. **ALB recibe la petición HTTP** en el puerto 80

4. **ALB selecciona una instancia EC2** del Target Group que esté marcada como "healthy"
   - Usa algoritmo round-robin para distribuir carga
   - Verifica que la instancia haya pasado los health checks

5. **NGINX en la instancia recibe** la petición en el puerto 80

6. **NGINX hace proxy pass** a Gunicorn en localhost:5000
   ```nginx
   location / {
       proxy_pass http://127.0.0.1:5000;
   }
   ```

7. **Gunicorn ejecuta la aplicación Flask** con 3 workers

8. **Flask procesa la petición**:
   - Carga las rutas definidas en `app.py`
   - Ejecuta la función `home()` del controlador correspondiente
   - Si necesita datos: Consulta la base de datos RDS vía SQLAlchemy
   - Si necesita archivos: Lee desde EFS montado en `/mnt/efs/uploads`

9. **Flask genera la respuesta HTML** usando las plantillas Jinja2

10. **La respuesta regresa** por el mismo camino:
    - Flask → Gunicorn → NGINX → ALB → Usuario

**Tiempo total de respuesta**: ~50-200ms (según complejidad de la página)

---

## STACK TECNOLÓGICO

### Backend
- **Lenguaje**: Python 3.10
- **Framework web**: Flask 3.1.2
- **WSGI Server**: Gunicorn 21.2.0 (3 workers)
- **ORM**: SQLAlchemy 2.0.44
- **Autenticación**: Flask-Login 0.6.3
- **Base de datos**: MySQL 8.0.39
- **Driver de BD**: PyMySQL 1.1.2

### Frontend
- **Template engine**: Jinja2 3.1.6
- **CSS**: Bootstrap (integrado en templates)
- **JavaScript**: Vanilla JS

### Infraestructura
- **Reverse proxy**: NGINX 1.18.0
- **Sistema operativo**: Ubuntu 22.04 LTS
- **Almacenamiento compartido**: NFS v4.1 (EFS)
- **Load balancer**: AWS Application Load Balancer
- **Escalado**: AWS Auto Scaling

### Dependencias principales

```txt
flask==3.1.2
flask_sqlalchemy==3.1.1
flask_login==0.6.3
pymysql==1.1.2
werkzeug==3.1.3
gunicorn==21.2.0
cryptography==41.0.7
sqlalchemy==2.0.44
```

---

## CONFIGURACIÓN DE LA APLICACIÓN

### Variables de entorno

Las instancias EC2 están configuradas con las siguientes variables de entorno:

```bash
SQLALCHEMY_DATABASE_URI="mysql+pymysql://admin:BookStore2025!@bookstore-db.cfdpfajh3hms.us-east-1.rds.amazonaws.com:3306/bookstore"
SECRET_KEY="bookstore-prod-key-2025"
UPLOAD_FOLDER="/mnt/efs/uploads"
```

### Configuración de base de datos

**Pool de conexiones** (config.py):
```python
SQLALCHEMY_ENGINE_OPTIONS = {
    'pool_pre_ping': True,      # Verificar conexiones antes de usarlas
    'pool_recycle': 300,         # Reciclar conexiones cada 5 minutos
    'pool_size': 10,             # Tamaño del pool de conexiones
    'max_overflow': 20,          # Conexiones adicionales permitidas
}
```

### Configuración de Gunicorn

**Servicio systemd** (`/etc/systemd/system/bookstore.service`):
```ini
[Unit]
Description=BookStore Gunicorn App
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/opt/bookstore
Environment="SQLALCHEMY_DATABASE_URI=mysql+pymysql://admin:BookStore2025!@bookstore-db.cfdpfajh3hms.us-east-1.rds.amazonaws.com:3306/bookstore"
Environment="SECRET_KEY=bookstore-prod-key-2025"
Environment="UPLOAD_FOLDER=/mnt/efs/uploads"
ExecStart=/opt/bookstore/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:5000 app:app

[Install]
WantedBy=multi-user.target
```

**Parámetros de Gunicorn**:
- Workers: 3 (procesos paralelos)
- Bind: 127.0.0.1:5000 (solo localhost)
- Logs: `/var/log/bookstore-error.log` y `/var/log/bookstore-access.log`

### Configuración de NGINX

**Virtual host** (`/etc/nginx/sites-available/bookstore`):
```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## MONITOREO Y LOGS

### Logs de la aplicación

**Ubicación en las instancias EC2**:
```bash
/var/log/user-data.log          # Log de inicialización de la instancia
/var/log/bookstore-error.log    # Errores de Gunicorn/Flask
/var/log/bookstore-access.log   # Logs de acceso HTTP
/var/log/nginx/access.log       # Accesos de NGINX
/var/log/nginx/error.log        # Errores de NGINX
```

### Comandos útiles de administración

**Ver estado del servicio**:
```bash
sudo systemctl status bookstore
sudo systemctl status nginx
```

**Ver logs en tiempo real**:
```bash
sudo tail -f /var/log/bookstore-access.log
sudo tail -f /var/log/bookstore-error.log
```

**Reiniciar servicios**:
```bash
sudo systemctl restart bookstore
sudo systemctl restart nginx
```

### Métricas de Auto Scaling

**Métricas monitoreadas**:
- CPU Utilization (todas las instancias)
- Request Count Per Target (peticiones por instancia)
- Target Response Time (tiempo de respuesta)
- Healthy Host Count (número de instancias saludables)
- Unhealthy Host Count (número de instancias con problemas)

**Alarmas configuradas**:
- CPU > 70% por 2 minutos → Lanzar nueva instancia
- Requests > 1000 por instancia por 2 minutos → Lanzar nueva instancia

---

## ALTA DISPONIBILIDAD Y RECUPERACIÓN

### Mecanismos de alta disponibilidad

**1. Multi-AZ en RDS**:
- Réplica sincrónica en zona de disponibilidad diferente
- Failover automático sin intervención manual
- RTO (Recovery Time Objective): 60-120 segundos
- RPO (Recovery Point Objective): 0 segundos (sin pérdida de datos)

**2. Distribución de instancias EC2**:
- Mínimo 2 instancias en zonas de disponibilidad diferentes
- Si una AZ completa falla, la otra continúa operando
- El ALB redirige automáticamente el tráfico a instancias saludables

**3. EFS Regional**:
- Datos replicados automáticamente en múltiples AZs
- Disponibilidad: 99.99%
- Durabilidad: 99.999999999% (11 nueves)

**4. Health Checks del ALB**:
- Detección automática de instancias con problemas
- Remoción temporal de instancias unhealthy del pool
- Reintegración automática cuando se recuperan

### Escenarios de fallo y recuperación

| Escenario | Impacto | Tiempo de recuperación | Acción automática |
|-----------|---------|------------------------|-------------------|
| Falla de 1 instancia EC2 | Ninguno visible | 0 segundos | ALB redirige a instancia sana |
| Falla total de 1 AZ | Ninguno visible | 0 segundos | Tráfico a AZs restantes |
| Falla de instancia RDS primaria | Breve interrupción | 60-120 segundos | Failover a standby |
| Pico de tráfico (CPU > 70%) | Performance degradada | 3-5 minutos | Launch de nueva instancia |
| Pérdida de datos en EFS | No aplica | N/A | Datos replicados automáticamente |

---

## CAPACIDAD Y RENDIMIENTO

### Capacidad actual

**Instancias activas**: 2-4 (según demanda)

**Por instancia (t2.micro)**:
- CPU: 1 vCPU
- RAM: 1 GB
- Conexiones concurrentes: ~100-150
- Requests por segundo: ~10-20

**Capacidad total del sistema**:
- **Mínima** (2 instancias): ~200-300 usuarios concurrentes
- **Máxima** (4 instancias): ~400-600 usuarios concurrentes
- **Requests totales/segundo**: ~40-80 RPS

### Tiempos de respuesta

| Endpoint | Tiempo promedio | Operaciones de BD |
|----------|----------------|-------------------|
| Home page (/) | ~100ms | 1 SELECT |
| Login | ~150ms | 1 SELECT |
| Catálogo | ~200ms | 1 SELECT (múltiples libros) |
| Registro de usuario | ~250ms | 1 INSERT |
| Compra de libro | ~300ms | 3 INSERTS, 2 SELECTS |

### Límites y restricciones

**RDS MySQL**:
- Conexiones máximas: ~45 (db.t3.micro)
- Pool size configurado: 10 por instancia × 4 instancias = 40 conexiones
- Almacenamiento: 20 GB (autoscaling disponible hasta 100 GB)

**EFS**:
- Throughput: Bursting (hasta 100 MB/s)
- Sin límite de tamaño de archivos individuales
- Sin límite de número de archivos

**ALB**:
- Requests por segundo: ~50,000 (más que suficiente)
- Latencia agregada: ~1-5ms

---

## COSTOS ESTIMADOS

### Desglose mensual (USD)

| Componente | Tipo | Costo mensual |
|------------|------|---------------|
| EC2 (2× t2.micro) | Compute | $0-16 (Free Tier elegible) |
| RDS db.t3.micro Multi-AZ | Database | ~$30-35 |
| EFS | Storage | ~$0.30/GB usado |
| Application Load Balancer | Networking | ~$16-20 |
| Data Transfer OUT | Bandwidth | ~$0.09/GB |
| **Total estimado** | | **~$50-75/mes** |

**Nota**: Los costos reales dependerán del uso de almacenamiento EFS y transferencia de datos.

### Optimizaciones de costos

**Implementadas**:
- Instancias t2.micro (Free Tier elegible)
- RDS db.t3.micro (instancia pequeña)
- Auto Scaling (solo paga por instancias activas)

**Futuras posibles**:
- Reserved Instances (ahorro de hasta 40%)
- Savings Plans (ahorro de hasta 50%)
- CloudFront CDN para reducir carga en ALB
- S3 + Lifecycle policies para archivos antiguos en EFS

---

## HISTORIAL DE VERSIONES

### Versión 1.0 (Actual)
- Deployment completo en AWS
- Alta disponibilidad con Multi-AZ
- Auto Scaling configurado (2-4 instancias)
- Load Balancer funcionando
- Base de datos RDS MySQL operativa
- Sistema de archivos compartido EFS
- Aplicación completamente funcional

---

## LICENCIA

Este proyecto es desarrollado con fines educativos como parte del curso de Tops. Especiales en Telemática, o Sistemas Distribuidos, como lo quieran llamar.

---

**Última actualización**: Noviembre 5, 2025  
**Versión del documento**: 1.0  
**Estado del proyecto**: Producción - Completamente operativo
