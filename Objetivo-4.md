# Objetivo 4

## Índice

1. [Resumen Ejecutivo](#resumen-ejecutivo)
2. [Arquitectura General](#arquitectura-general)
3. [Microservicios](#microservicios)
4. [Patrón CQRS](#patrón-cqrs)
5. [Infraestructura](#infraestructura)
6. [Flujos de Datos](#flujos-de-datos)
7. [API Reference](#api-reference)
8. [Despliegue](#despliegue)
9. [Testing](#testing)
10. [Troubleshooting](#troubleshooting)

---

## Resumen Ejecutivo
### Enlace al repositorio del proyecto en microservicios 

https://github.com/jalopezg4/Top.Tel-P2

### Descripción del Proyecto
BookStore es una aplicación de comercio electrónico migrada desde una arquitectura monolítica a microservicios. El sistema permite la gestión de libros, autenticación de usuarios, y procesamiento de compras con pago y entrega.

### Objetivos Cumplidos
**Microservicio 1:** Autenticación (registro, login, logout)  
**Microservicio 2:** Catálogo (consulta de libros - lado Query/CQRS)  
**Microservicio 3:** Compra/Pago/Entrega + CRUD de libros (lado Command/CQRS)  
**Patrón CQRS:** Separación Command/Query con eventos asíncronos  
**Event-Driven Architecture:** RabbitMQ como message broker  

### Stack Tecnológico
- **Backend:** Python 3.x, Flask
- **Bases de Datos:** MySQL (Store), SQLite (Auth, Catalog)
- **Message Broker:** RabbitMQ
- **Contenedorización:** Docker & Docker Compose
- **Frontend:** HTML, Bootstrap (Jinja2 templates)

---

## Arquitectura General

### Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                         USUARIO (Browser)                        │
└──────────────────────────┬──────────────────────────────────────┘
                           │ HTTP
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Frontend Gateway (Port 5000)                   │
│           ┌──────────────────────────────────────┐              │
│           │  • Interfaz Web (HTML/Bootstrap)     │              │
│           │  • API Gateway (orquestación)        │              │
│           │  • Session Management                │              │
│           └──────────────────────────────────────┘              │
└───┬──────────────┬──────────────┬─────────────────────────────┘
    │              │              │
    │ HTTP         │ HTTP         │ HTTP
    ▼              ▼              ▼
┌──────────┐  ┌──────────┐  ┌────────────────────┐
│   Auth   │  │ Catalog  │  │       Store        │
│ Service  │  │ Service  │  │     Service        │
│ (5001)   │  │ (5002)   │  │     (5003)         │
├──────────┤  ├──────────┤  ├────────────────────┤
│ SQLite   │  │ SQLite   │  │      MySQL         │
│ (auth.db)│  │(catalog. │  │   (bookstore)      │
│          │  │   db)    │  │                    │
└──────────┘  └────┬─────┘  └────────┬───────────┘
                   │                 │
                   │ AMQP            │ AMQP
                   │ (Consumer)      │ (Publisher)
                   │                 │
                   └────────┬────────┘
                            ▼
                   ┌─────────────────┐
                   │   RabbitMQ      │
                   │   (5672/15672)  │
                   │                 │
                   │  Exchange:      │
                   │  book_events    │
                   │  (fanout)       │
                   └─────────────────┘
```

### Principios de Diseño

#### 1. **Separación de Responsabilidades**
Cada microservicio tiene una responsabilidad única y bien definida:
- **Auth Service:** Gestión de identidad y acceso
- **Catalog Service:** Consultas de solo lectura (Query Side - CQRS)
- **Store Service:** Operaciones de escritura y transacciones (Command Side - CQRS)
- **Frontend Gateway:** Orquestación y UI

#### 2. **Database per Service**
Cada microservicio tiene su propia base de datos:
- **Auth:** SQLite (bajo volumen, datos sensibles)
- **Catalog:** SQLite (optimizado para lecturas rápidas)
- **Store:** MySQL (transaccional, ACID compliance)

#### 3. **Event-Driven Communication**
- Comunicación asíncrona mediante RabbitMQ
- Eventos publicados: `book_created`, `book_updated`, `book_deleted`
- Patrón Pub/Sub con exchange tipo `fanout`

#### 4. **API Gateway Pattern**
Frontend Gateway actúa como punto de entrada único:
- Enrutamiento de peticiones
- Agregación de respuestas
- Gestión de sesiones
- Manejo de errores centralizado

---

## Microservicios

### Auth Service (Puerto 5001)

#### Descripción
Microservicio responsable de la autenticación y gestión de usuarios.

#### Tecnologías
- **Framework:** Flask
- **ORM:** SQLAlchemy
- **Base de Datos:** SQLite (`auth.db`)
- **Seguridad:** Werkzeug (password hashing con PBKDF2)

#### Modelo de Datos

```python
class User:
    id: Integer (PK)
    username: String(150) [unique, not null]
    email: String(150) [unique, not null]
    password_hash: String(200) [not null]
```

#### Endpoints

| Método | Ruta | Descripción | Request Body | Response |
|--------|------|-------------|--------------|----------|
| GET | `/` | Health check | - | `{"service": "auth", "status": "ok"}` |
| POST | `/register` | Registrar nuevo usuario | `{username, email, password}` | `201: {id, username, email}` |
| POST | `/login` | Iniciar sesión | `{email, password}` | `200: {message, user: {...}}` |
| GET | `/users` | Listar todos los usuarios | - | `200: [{id, username, email}, ...]` |

#### Ejemplos de Uso

**Registrar Usuario:**
```bash
curl -X POST http://localhost:5001/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "john_doe",
    "email": "john@example.com",
    "password": "securePass123"
  }'
```

**Login:**
```bash
curl -X POST http://localhost:5001/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "securePass123"
  }'
```

#### Archivos Principales
- `services/auth_service/app.py` - Lógica del servicio
- `services/auth_service/requirements.txt` - Dependencias
- `services/auth_service/Dockerfile` - Configuración de contenedor

---

### Catalog Service (Puerto 5002) - QUERY SIDE (CQRS)

#### Descripción
Microservicio de solo lectura optimizado para consultas de catálogo. Implementa el lado **Query** del patrón CQRS. Mantiene una réplica local de los libros sincronizada mediante eventos de RabbitMQ.

#### Tecnologías
- **Framework:** Flask
- **ORM:** SQLAlchemy
- **Base de Datos:** SQLite (`catalog.db`)
- **Message Broker:** Pika (RabbitMQ client)

#### Modelo de Datos

```python
class Book:
    id: Integer (PK)
    title: String(200)
    author: String(200)
    description: Text (nullable)
    price: Float
    stock: Integer
```

#### Endpoints

| Método | Ruta | Descripción | Response |
|--------|------|-------------|----------|
| GET | `/` | Health check | `{"service": "catalog", "status": "ok"}` |
| GET | `/catalog` | Listar todos los libros | `200: [{id, title, author, description, price, stock}, ...]` |

#### Event Consumer (RabbitMQ)

El servicio consume eventos del exchange `book_events`:

**Eventos Procesados:**
1. **book_created:** Inserta nuevo libro en la réplica local
2. **book_updated:** Actualiza libro existente
3. **book_deleted:** Elimina libro de la réplica

**Código de Procesamiento:**
```python
def process_book_event(ch, method, properties, body):
    event = json.loads(body)
    event_type = event['type']  # book_created | book_updated | book_deleted
    book_data = event['book']
    
    if event_type == 'book_created':
        book = Book(**book_data)
        db.session.merge(book)
    elif event_type == 'book_updated':
        # Actualizar campos del libro
    elif event_type == 'book_deleted':
        # Eliminar libro
    
    db.session.commit()
```

#### Archivos Principales
- `services/catalog_service/app.py` - Lógica del servicio + consumer
- `services/catalog_service/requirements.txt` - `flask`, `flask_sqlalchemy`, `pika`
- `services/catalog_service/Dockerfile`

---

### Store Service (Puerto 5003) - COMMAND SIDE (CQRS)

#### Descripción
Microservicio transaccional que maneja el CRUD completo de libros. Implementa el lado **Command** del patrón CQRS. Publica eventos a RabbitMQ cuando se modifican los datos.

#### Tecnologías
- **Framework:** Flask
- **ORM:** SQLAlchemy
- **Base de Datos:** MySQL 8
- **Message Broker:** Pika (RabbitMQ client)

#### Modelo de Datos

```python
class Book:
    id: Integer (PK, autoincrement)
    title: String(200) [not null]
    author: String(200)
    description: Text (nullable)
    price: Float [default: 0.0]
    stock: Integer [default: 0]
    user_id: Integer [not null] (FK referencia user)
```

#### Endpoints

| Método | Ruta | Descripción | Request Body | Response |
|--------|------|-------------|--------------|----------|
| GET | `/` | Health check | - | `{"service": "store", "status": "ok"}` |
| GET | `/books` | Listar libros | Query: `user_id` (opcional) | `200: [books...]` |
| GET | `/books/<id>` | Obtener libro por ID | - | `200: {book}` o `404` |
| POST | `/books` | Crear nuevo libro | `{title, author, description, price, stock, user_id}` | `201: {book}` + **evento book_created** |
| PUT | `/books/<id>` | Actualizar libro | `{title, author, description, price, stock}` | `200: {book}` + **evento book_updated** |
| DELETE | `/books/<id>` | Eliminar libro | - | `204` + **evento book_deleted** |

#### Event Publisher (RabbitMQ)

**Exchange:** `book_events` (tipo: fanout, durable)

**Función de Publicación:**
```python
def publish_event(event_type, book_data):
    channel = get_rabbitmq_channel()
    message = {
        'type': event_type,  # book_created | book_updated | book_deleted
        'book': book_data
    }
    channel.basic_publish(
        exchange='book_events',
        routing_key='',
        body=json.dumps(message),
        properties=pika.BasicProperties(delivery_mode=2)  # persistent
    )
```

**Ejemplo de Evento:**
```json
{
  "type": "book_created",
  "book": {
    "id": 1,
    "title": "1984",
    "author": "George Orwell",
    "description": "Novela distópica",
    "price": 19.99,
    "stock": 10,
    "user_id": 1
  }
}
```

#### Ejemplos de Uso

**Crear Libro:**
```bash
curl -X POST http://localhost:5003/books \
  -H "Content-Type: application/json" \
  -d '{
    "title": "El Principito",
    "author": "Antoine de Saint-Exupéry",
    "description": "Fábula filosófica",
    "price": 15.99,
    "stock": 5,
    "user_id": 1
  }'
```

**Actualizar Libro:**
```bash
curl -X PUT http://localhost:5003/books/1 \
  -H "Content-Type: application/json" \
  -d '{
    "title": "El Principito",
    "author": "Antoine de Saint-Exupéry",
    "description": "Fábula filosófica actualizada",
    "price": 18.99,
    "stock": 8
  }'
```

**Eliminar Libro:**
```bash
curl -X DELETE http://localhost:5003/books/1
```

#### Archivos Principales
- `services/store_service/app.py` - Lógica del servicio + publisher
- `services/store_service/requirements.txt` - `flask`, `flask_sqlalchemy`, `pymysql`, `pika`
- `services/store_service/Dockerfile`

---

### Frontend Gateway (Puerto 5000) - API GATEWAY + UI

#### Descripción
Microservicio que actúa como **único punto de entrada** para los usuarios finales. Implementa el patrón **API Gateway** orquestando llamadas a los microservicios backend y sirviendo la interfaz web completa. Es el **cerebro de la aplicación** que coordina la comunicación entre el usuario y los servicios internos... En general una copia del original.

#### Tecnologías
- **Framework:** Flask 2.x
- **Templates:** Jinja2 (11 templates HTML con Bootstrap 5)
- **HTTP Client:** Requests library (para llamadas inter-servicios)
- **Session Management:** Flask Sessions con secret key
- **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript vanilla

#### Responsabilidades Detalladas

1. **Interfaz de Usuario (UI Layer):**
   - Renderiza templates HTML con datos dinámicos
   - Maneja formularios de registro, login, CRUD de libros
   - Implementa navegación consistente (navbar, breadcrumbs)
   - Gestiona mensajes flash (success/error notifications)
   - Responsive design con Bootstrap

2. **API Gateway (Orchestration Layer):**
   - **Enrutamiento:** Dirige peticiones al microservicio correcto
   - **Agregación:** Combina respuestas de múltiples servicios
   - **Transformación:** Adapta formatos entre frontend y backend
   - **Load Balancing:** Preparado para múltiples instancias (futuro)
   - **Rate Limiting:** Control de tráfico (futuro)

3. **Session Management:**
   - Gestiona estado de autenticación del usuario
   - Almacena datos temporales de compra (carrito simulado)
   - Mantiene contexto entre requests HTTP
   - Timeout configurable de sesiones

4. **Error Handling:**
   - Captura excepciones de servicios caídos
   - Timeout management (5 segundos por default)
   - Fallback responses cuando servicios no disponibles
   - Logging centralizado de errores

5. **Security Layer:**
   - CSRF protection (Flask-WTF ready)
   - Session hijacking prevention
   - XSS protection en templates (Jinja2 auto-escape)
   - Password no se almacena (proxy a Auth Service)

#### Arquitectura Interna

```
Frontend Gateway (Port 5000)
│
├── app.py (441 líneas)
│   ├── Configuration
│   │   ├── AUTH_SERVICE_URL
│   │   ├── CATALOG_SERVICE_URL
│   │   └── STORE_SERVICE_URL
│   │
│   ├── Helper Functions
│   │   ├── get_current_user() → Obtiene usuario de session
│   │   └── @login_required → Decorador de autenticación
│   │
│   ├── Routes (15 endpoints)
│   │   ├── Home & Auth (4 rutas)
│   │   │   ├── GET / → home.html
│   │   │   ├── GET/POST /login → Proxy a Auth Service
│   │   │   ├── GET/POST /register → Proxy a Auth Service
│   │   │   └── GET /logout → Limpia session
│   │   │
│   │   ├── Catalog (1 ruta)
│   │   │   └── GET /catalog → Proxy a Catalog Service
│   │   │
│   │   ├── Book Management (4 rutas)
│   │   │   ├── GET /my_books → Proxy a Store (filter by user_id)
│   │   │   ├── GET/POST /add_book → Proxy a Store (POST /books)
│   │   │   ├── GET/POST /edit_book/<id> → Proxy a Store (PUT /books/<id>)
│   │   │   └── POST /delete_book/<id> → Proxy a Store (DELETE /books/<id>)
│   │   │
│   │   ├── Purchase Flow (3 rutas)
│   │   │   ├── POST /buy/<id> → Validación + Session storage
│   │   │   ├── GET/POST /payment/<id> → Mock de pagos
│   │   │   └── GET/POST /delivery/<id> → Actualiza stock en Store
│   │   │
│   │   ├── Admin (1 ruta)
│   │   │   └── GET /admin/users → Proxy a Auth Service
│   │   │
│   │   └── Debug (1 ruta)
│   │       └── GET /debug → Muestra URLs configuradas
│   │
│   └── Context Processor
│       └── inject_user() → Disponibiliza current_user en templates
│
├── templates/ (11 archivos HTML)
│   ├── base.html → Layout maestro (navbar, footer, flash messages)
│   ├── home.html → Landing page
│   ├── login.html → Formulario de login
│   ├── register.html → Formulario de registro
│   ├── catalog.html → Grid de libros disponibles
│   ├── my_books.html → Tabla de libros del usuario
│   ├── add_book.html → Formulario agregar libro
│   ├── edit_book.html → Formulario editar libro
│   ├── payment.html → Métodos de pago (mock)
│   ├── delivery_options.html → Proveedores de entrega (mock)
│   └── list_users.html → Tabla de usuarios registrados
│
├── requirements.txt
│   ├── flask
│   └── requests
│
└── Dockerfile
    └── Python 3.9-slim + dependencies
```

#### Rutas Principales

**Autenticación:**
- `GET/POST /login` - Página de inicio de sesión
- `GET/POST /register` - Página de registro
- `GET /logout` - Cerrar sesión

**Catálogo:**
- `GET /catalog` - Mostrar todos los libros (llama a Catalog Service)

**Gestión de Libros (requiere login):**
- `GET /my_books` - Mis libros (llama a Store Service con `user_id`)
- `GET/POST /add_book` - Agregar nuevo libro
- `GET/POST /edit_book/<id>` - Editar libro
- `POST /delete_book/<id>` - Eliminar libro

#### Rutas Principales (Detalladas)

##### Home & Debug

**`GET /`**
- **Template:** `home.html`
- **Descripción:** Landing page con bienvenida
- **Muestra:** Navbar, opciones de login/register o nombre de usuario
- **No requiere autenticación**

**`GET /debug`**
- **Response JSON:**
  ```json
  {
    "AUTH_SERVICE_URL": "http://auth:5001",
    "CATALOG_SERVICE_URL": "http://catalog:5002",
    "STORE_SERVICE_URL": "http://store:5000"
  }
  ```
- **Uso:** Verificar configuración de URLs de servicios

##### Autenticación (Auth Proxy)

**`GET/POST /login`**
- **Template:** `login.html`
- **POST Request a Auth Service:**
  ```python
  requests.post(f'{AUTH_SERVICE_URL}/login', 
                json={'email': email, 'password': password})
  ```
- **En éxito:**
  - Guarda usuario en `session['user']`
  - Flash message: "Inicio de sesión exitoso"
  - Redirect a `/catalog`
- **En error 401:**
  - Flash: "Email o contraseña incorrectos"
- **Maneja:** Timeouts, conexión perdida

**`GET/POST /register`**
- **Template:** `register.html`
- **POST Request a Auth Service:**
  ```python
  requests.post(f'{AUTH_SERVICE_URL}/register',
                json={'username': name, 'email': email, 'password': password})
  ```
- **En éxito (201):**
  - Flash: "Registro exitoso. Por favor inicia sesión."
  - Redirect a `/login`
- **En error:**
  - Muestra mensaje de error del backend

**`GET /logout`**
- **Requiere:** Login
- **Acción:**
  ```python
  session.pop('user', None)
  ```
- **Flash:** "Sesión cerrada"
- **Redirect:** `/` (home)

##### Catálogo (Catalog Proxy)

**`GET /catalog`**
- **Template:** `catalog.html`
- **Request a Catalog Service:**
  ```python
  response = requests.get(f'{CATALOG_SERVICE_URL}/catalog')
  books = response.json()
  ```
- **Renderiza:** Grid de libros con botón "Comprar"
- **Pública:** No requiere autenticación
- **Manejo de errores:** Si Catalog no responde, muestra array vacío

##### Gestión de Libros (Store Proxy)

**`GET /my_books`**
- **Requiere:** Login
- **Template:** `my_books.html`
- **Request a Store Service:**
  ```python
  requests.get(f'{STORE_SERVICE_URL}/books', 
               params={'user_id': session['user']['id']})
  ```
- **Renderiza:** Tabla de libros del usuario con botones Editar/Eliminar
- **Botón:** "Agregar Nuevo Libro"

**`GET/POST /add_book`**
- **Requiere:** Login
- **Template:** `add_book.html`
- **POST Request a Store Service:**
  ```python
  requests.post(f'{STORE_SERVICE_URL}/books',
                json={
                  'title': title,
                  'author': author,
                  'description': description,
                  'price': float(price),
                  'stock': int(stock),
                  'user_id': session['user']['id']
                })
  ```
- **Side Effect:** Store publica evento `book_created` a RabbitMQ
- **En éxito (201):**
  - Flash: "Libro agregado exitosamente"
  - Redirect a `/my_books`

**`GET/POST /edit_book/<int:book_id>`**
- **Requiere:** Login
- **Template:** `edit_book.html`
- **GET:** Obtiene datos del libro
  ```python
  requests.get(f'{STORE_SERVICE_URL}/books/{book_id}')
  ```
- **POST:** Actualiza libro
  ```python
  requests.put(f'{STORE_SERVICE_URL}/books/{book_id}',
               json={title, author, description, price, stock})
  ```
- **Side Effect:** Store publica evento `book_updated` a RabbitMQ
- **En éxito:**
  - Flash: "Libro actualizado exitosamente"
  - Redirect a `/my_books`

**`POST /delete_book/<int:book_id>`**
- **Requiere:** Login
- **Request a Store Service:**
  ```python
  requests.delete(f'{STORE_SERVICE_URL}/books/{book_id}')
  ```
- **Side Effect:** Store publica evento `book_deleted` a RabbitMQ
- **En éxito (204):**
  - Flash: "Libro eliminado exitosamente"
- **Redirect:** `/my_books`

##### Flujo de Compra (Purchase Flow)

**`POST /buy/<int:book_id>`**
- **Requiere:** Login
- **Template origen:** `catalog.html` (formulario)
- **Parámetros form:**
  - `quantity`: int
  - `price`: float
- **Proceso:**
  1. Obtiene libro de Store: `GET /books/{book_id}`
  2. Valida stock disponible: `book['stock'] >= quantity`
  3. Calcula total: `total_price = price * quantity`
  4. **NO REDUCE STOCK** (importante)
  5. Crea purchase ID: `int(time.time())`
  6. Guarda en sesión:
     ```python
     session['current_purchase'] = {
       'id': purchase_id,
       'book_id': book_id,
       'book_title': book['title'],
       'quantity': quantity,
       'total_price': total_price,
       'user_id': session['user']['id'],
       'status': 'Pending Payment'
     }
     ```
  7. Redirect a `/payment/{purchase_id}`

**`GET/POST /payment/<int:purchase_id>`**
- **Requiere:** Login
- **Template:** `payment.html`
- **GET:** Muestra formulario de métodos de pago
  - Obtiene purchase de `session['current_purchase']`
  - Valida que `purchase['id'] == purchase_id`
- **POST:**
  - Recibe `method` (Credit Card, PayPal, Cash, etc.)
  - Recibe `amount`
  - Actualiza sesión:
    ```python
    purchase['status'] = 'Paid'
    purchase['payment_method'] = method
    ```
  - Flash: "Pago pendiente con {method}"
  - Redirect a `/delivery/{purchase_id}`

**`GET/POST /delivery/<int:purchase_id>`**
- **Requiere:** Login
- **Template:** `delivery_options.html`
- **GET:** Muestra proveedores de entrega (mock)
  ```python
  providers = [
    {'id': 1, 'name': 'DHL', 'coverage_area': 'Internacional', 'cost': 50.0},
    {'id': 2, 'name': 'FedEx', 'coverage_area': 'Internacional', 'cost': 45.0},
    {'id': 3, 'name': 'Envia', 'coverage_area': 'Nacional', 'cost': 20.0},
    {'id': 4, 'name': 'Servientrega', 'coverage_area': 'Nacional', 'cost': 15.0}
  ]
  ```
- **POST: AQUÍ SE REDUCE EL STOCK**
  1. Recibe `provider_id` del form
  2. Obtiene libro actual: `GET /books/{book_id}`
  3. Calcula nuevo stock: `updated_stock = book['stock'] - quantity`
  4. Actualiza en Store:
     ```python
     requests.put(f'{STORE_SERVICE_URL}/books/{book_id}',
                  json={...book, 'stock': updated_stock})
     ```
  5. **Side Effect:** Store publica `book_updated` → Catalog sincroniza
  6. Flash: "Compra completada! Entrega asignada a {provider}. Stock actualizado."
  7. Limpia sesión: `session.pop('current_purchase')`
  8. Redirect a `/catalog`

**Razón del diseño:**
- Stock se reduce solo cuando compra se CONFIRMA completamente
- Permite cancelar en payment sin afectar inventario
- Evita stock bloqueado por carritos abandonados

##### 👥 Administración

**`GET /admin/users`**
- **Requiere:** Login
- **Template:** `list_users.html`
- **Request a Auth Service:**
  ```python
  requests.get(f'{AUTH_SERVICE_URL}/users')
  ```
- **Renderiza:** Tabla de usuarios registrados
- **Campos:** ID, Name (username), Email
- **Futuro:** Agregar control de permisos (solo admin)

#### Configuración de Servicios

```python
AUTH_SERVICE_URL = os.getenv('AUTH_SERVICE_URL', 'http://auth:5001')
CATALOG_SERVICE_URL = os.getenv('CATALOG_SERVICE_URL', 'http://catalog:5002')
STORE_SERVICE_URL = os.getenv('STORE_SERVICE_URL', 'http://store:5000')
SECRET_KEY = os.getenv('SECRET_KEY', 'secretkey-for-frontend')
```

**Variables de entorno en Docker Compose:**
```yaml
environment:
  - FLASK_ENV=development
  - AUTH_SERVICE_URL=http://auth:5001
  - CATALOG_SERVICE_URL=http://catalog:5002
  - STORE_SERVICE_URL=http://store:5000
```

#### Manejo de Sesiones

**Configuración:**
```python
app.secret_key = os.getenv('SECRET_KEY', 'secretkey-for-frontend')
```

**Estructura de Sesión del Usuario:**
```python
session['user'] = {
    'id': 1,
    'username': 'john_doe',
    'email': 'john@example.com',
    'name': 'john_doe'
}
```

**Estructura de Sesión de Compra:**
```python
session['current_purchase'] = {
    'id': 1699641234,          # Timestamp como ID
    'book_id': 5,
    'book_title': '1984',
    'quantity': 2,
    'total_price': 39.98,
    'user_id': 1,
    'status': 'Pending Payment',  # Luego cambia a 'Paid'
    'payment_method': 'Credit Card'  # Se agrega en /payment
}
```

**Helper Functions:**
```python
def get_current_user():
    """Retorna el usuario actual de la sesión o None"""
    return session.get('user')

def login_required(f):
    """Decorador para rutas que requieren autenticación"""
    @wraps(f)
    def decorated_function(*args, **kwargs):
        if 'user' not in session:
            flash('Debes iniciar sesión primero')
            return redirect(url_for('login'))
        return f(*args, **kwargs)
    return decorated_function
```

**Context Processor:**
```python
@app.context_processor
def inject_user():
    """Hace current_user disponible en todos los templates"""
    user = get_current_user()
    class CurrentUser:
        @property
        def is_authenticated(self):
            return user is not None and bool(user)
        
        @property
        def name(self):
            return user.get('name', '') if user else ''
        
        @property
        def id(self):
            return user.get('id') if user else None
    
    return dict(current_user=CurrentUser())
```

**Uso en templates:**
```jinja2
{% if current_user.is_authenticated %}
  <p>Bienvenido, {{ current_user.name }}!</p>
  <a href="{{ url_for('logout') }}">Cerrar Sesión</a>
{% else %}
  <a href="{{ url_for('login') }}">Iniciar Sesión</a>
{% endif %}
```

#### Templates HTML (11 archivos)

**1. base.html** - Layout maestro
- **Navbar:** Logo, links (Home, Catalog, My Books, Login/Logout)
- **Flash messages:** Alert boxes (success/danger/warning)
- **Block content:** {% block content %}{% endblock %}
- **Footer:** Copyright
- **Bootstrap 5:** CDN CSS/JS

**2. home.html**
- **Extends:** base.html
- **Contenido:** Hero section, bienvenida
- **CTAs:** "Ver Catálogo", "Registrarse"

**3. login.html**
- **Form:** Email, Password
- **Action:** POST /login
- **Link:** "¿No tienes cuenta? Regístrate"

**4. register.html**
- **Form:** Name, Email, Password
- **Action:** POST /register
- **Link:** "¿Ya tienes cuenta? Inicia sesión"

**5. catalog.html**
- **Grid:** Cards de libros (Bootstrap grid)
- **Card:** Imagen placeholder, Título, Autor, Precio
- **Form por libro:** Cantidad (input number), Botón "Comprar"
- **Action:** POST /buy/{book.id}

**6. my_books.html**
- **Tabla:** Título, Autor, Precio, Stock, Acciones
- **Botones:** Editar (GET /edit_book/{id}), Eliminar (POST /delete_book/{id})
- **Botón superior:** "Agregar Nuevo Libro" (GET /add_book)

**7. add_book.html**
- **Form:** Título, Autor, Descripción (textarea), Precio, Stock
- **Action:** POST /add_book
- **Validation:** HTML5 required, min/max

**8. edit_book.html**
- **Similar a add_book.html**
- **Pre-filled:** Valores actuales del libro
- **Action:** POST /edit_book/{book.id}

**9. payment.html**
- **Radio buttons:** Métodos de pago (Credit Card, PayPal, Cash on Delivery, Bank Transfer)
- **Resumen:** Book title, Quantity, Total price
- **Action:** POST /payment/{purchase_id}

**10. delivery_options.html**
- **Lista de proveedores:** DHL, FedEx, Envia, Servientrega
- **Cada opción:** Name, Coverage area, Cost
- **Radio buttons:** Seleccionar proveedor
- **Action:** POST /delivery/{purchase_id}

**11. list_users.html**
- **Tabla:** ID, Name, Email
- **Iteración:** {% for user in users %}
- **Sin acciones:** Solo visualización (futuro: edit/delete)

#### Manejo de Errores

**Request Timeout:**
```python
try:
    response = requests.get(url, timeout=5)
except requests.exceptions.Timeout:
    flash('La conexión tardó demasiado. Intenta nuevamente.')
```

**Service Unavailable:**
```python
except requests.exceptions.RequestException as e:
    flash(f'Error de conexión: {str(e)}')
    app.logger.error(f"Connection error: {str(e)}")
```

**HTTP Errors:**
```python
if response.status_code == 200:
    # Success
elif response.status_code == 401:
    flash('Credenciales incorrectas')
elif response.status_code == 404:
    flash('Recurso no encontrado')
else:
    flash(f'Error: {response.status_code}')
```

**Fallback Responses:**
```python
try:
    books = response.json()
except:
    books = []  # Array vacío si falla JSON parsing
```

#### Logging

```python
import logging

# Logs en consola y archivo
app.logger.info(f"Intentando agregar libro con user_id={user_id}")
app.logger.warning(f"Failed login attempt for email: {email}")
app.logger.error(f"Login error: {response.status_code} - {response.text}")
```

**Visualización en Docker:**
```bash
docker compose logs -f frontend
```

#### Características de Seguridad

**Password Hashing:** No maneja passwords (delega a Auth Service)  
**Session Security:** Secret key configurable  
**XSS Protection:** Jinja2 auto-escape activado  
**CSRF Protection:** Listo para Flask-WTF  
**Input Validation:** HTML5 + Backend validation  
**Timeout Management:** 5 segundos por request  

#### Archivos del Servicio

**Estructura de directorios:**
```
services/frontend_gateway/
├── app.py                  # 441 líneas - Lógica principal
├── requirements.txt        # flask, requests
├── Dockerfile             # Python 3.9-slim
└── templates/
    ├── base.html          # Layout maestro
    ├── home.html          # Landing page
    ├── login.html         # Login form
    ├── register.html      # Register form
    ├── catalog.html       # Books grid
    ├── my_books.html      # User's books table
    ├── add_book.html      # Add book form
    ├── edit_book.html     # Edit book form
    ├── payment.html       # Payment methods
    ├── delivery_options.html  # Delivery providers
    └── list_users.html    # Users table (admin)
```

**requirements.txt:**
```
flask
requests
```

**Dockerfile:**
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "app.py"]
```

#### Métricas del Código

- **Total de líneas:** 441
- **Rutas definidas:** 15
- **Templates:** 11
- **Decoradores custom:** 1 (@login_required)
- **Helper functions:** 2 (get_current_user, inject_user)
- **Dependencias externas:** 3 microservicios (Auth, Catalog, Store)

---

## Patrón CQRS (Command Query Responsibility Segregation)

### Concepto

CQRS separa las operaciones de **lectura (Query)** y **escritura (Command)** en diferentes modelos y servicios.

### Implementación en BookStore

#### Command Side: Store Service
- **Responsabilidad:** Operaciones de escritura (CREATE, UPDATE, DELETE)
- **Base de Datos:** MySQL (transaccional, ACID)
- **Acciones:**
  1. Recibe petición de modificación
  2. Valida y persiste en MySQL
  3. Publica evento a RabbitMQ
  4. Retorna respuesta inmediata

#### Query Side: Catalog Service
- **Responsabilidad:** Operaciones de lectura (SELECT)
- **Base de Datos:** SQLite (optimizada para lecturas)
- **Acciones:**
  1. Consume eventos de RabbitMQ
  2. Actualiza réplica local (eventual consistency)
  3. Responde consultas desde réplica local (rápido)

### Flujo Completo CQRS

```
┌─────────────────────────────────────────────────────────────────┐
│                    FLUJO CQRS COMPLETO                          │
└─────────────────────────────────────────────────────────────────┘

1. COMANDO (Crear Libro):
   Usuario (Frontend) 
   ──POST /books──> Store Service
                    │
                    ├─> INSERT INTO books (MySQL)
                    │
                    └─> publish_event('book_created', book_data)
                            │
                            ▼
                        RabbitMQ
                        (Exchange: book_events)

2. EVENTO PROPAGADO:
                        RabbitMQ
                            │
                            │ (fanout)
                            ▼
                        Catalog Service (Consumer)
                            │
                            ├─> Recibe evento 'book_created'
                            │
                            └─> INSERT/MERGE INTO book (SQLite)

3. QUERY (Listar Libros):
   Usuario (Frontend)
   ──GET /catalog──> Catalog Service
                     │
                     └─> SELECT * FROM book (SQLite local)
                             │
                             ▼
                         Respuesta inmediata
                         (sin tocar Store Service)
```

### Ventajas del Patrón CQRS

**Escalabilidad Independiente:**
- Catalog puede escalar horizontalmente para alto tráfico de lectura
- Store maneja escrituras con garantías ACID

**Optimización Específica:**
- SQLite para lecturas (rápido, sin red)
- MySQL para escrituras (transaccional, confiable)

**Resiliencia:**
- Si Store cae, las consultas siguen funcionando
- Eventual consistency: datos se sincronizan cuando los servicios se recuperan

**Separación de Modelos:**
- Query model puede tener diferentes campos/índices que Command model
- Simplifica las consultas complejas

### Eventual Consistency

**Importante:** Existe un pequeño delay (milisegundos) entre:
1. Store persiste en MySQL
2. Catalog recibe evento y actualiza SQLite

**Mitigación:**
- RabbitMQ garantiza entrega de mensajes (durable, persistent)
- Consumer tiene retry automático en caso de fallo
- Frontend puede mostrar datos frescos desde Store si es crítico

---

## Infraestructura

### RabbitMQ Message Broker

#### Configuración

**Puertos:**
- `5672`: AMQP (protocolo de mensajería)
- `15672`: Management UI (http://localhost:15672)

**Credenciales:**
- Usuario: `guest`
- Password: `guest`

#### Exchange

**Nombre:** `book_events`  
**Tipo:** `fanout` (broadcast a todas las colas suscritas)  
**Durable:** `true` (persiste tras reinicio)

#### Queues

**Catalog Queue:**
- Tipo: Exclusiva (se crea/destruye con el consumer)
- Binding: Suscrita a exchange `book_events`
- Auto-ACK: `true`

#### Visualización en RabbitMQ Management UI

1. Acceder a http://localhost:15672
2. Login: guest/guest
3. **Pestaña "Exchanges":** Ver `book_events`
4. **Pestaña "Queues and Streams":** Ver colas activas
5. **Pestaña "Connections":** Ver conexiones de Store y Catalog

---

### Bases de Datos

#### MySQL (Store Service)

**Configuración:**
- **Puerto:** `3307` (host) → `3306` (contenedor)
- **Base de datos:** `bookstore`
- **Usuario:** `bookstore_user`
- **Password:** `bookstore_pass`
- **Root Password:** `root_pass`
- **Volumen:** `db_data` (persistencia)

**Acceso:**
```bash
docker compose exec db mysql -u bookstore_user -pbookstore_pass bookstore
```

**Tablas:**
- `book` - Libros con relación a usuario

#### SQLite (Auth y Catalog)

**Auth Service:**
- Archivo: `services/auth_service/auth.db`
- Tablas: `user`

**Catalog Service:**
- Archivo: `services/catalog_service/catalog.db`
- Tablas: `book` (réplica)

---

### Docker Compose

#### Servicios Definidos

```yaml
services:
  db:           # MySQL 8
  rabbitmq:     # RabbitMQ 3 con Management
  store:        # Store Service (Python/Flask)
  catalog:      # Catalog Service (Python/Flask)
  auth:         # Auth Service (Python/Flask)
  frontend:     # Frontend Gateway (Python/Flask)
```

#### Red Interna

**Nombre:** `bookstore_net`  
**Tipo:** Bridge network (comunicación interna entre contenedores)

**Resolución DNS:**
- `http://auth:5001` (interno)
- `http://catalog:5002` (interno)
- `http://store:5000` (interno)
- `http://db:3306` (interno)
- `http://rabbitmq:5672` (interno)

#### Volúmenes

**db_data:** Persistencia de datos MySQL

---

## Flujos de Datos

### Flujo 1: Registro de Usuario

```
Browser
  │
  └─> POST /register (Frontend)
        │
        └─> POST http://auth:5001/register
              │
              ├─> Validar datos
              ├─> Hash password
              ├─> INSERT INTO user
              └─> Response 201 {id, username, email}
                    │
                    └─> Redirect to /login
```

### Flujo 2: Login de Usuario

```
Browser
  │
  └─> POST /login (Frontend)
        │
        └─> POST http://auth:5001/login
              │
              ├─> SELECT user WHERE email=?
              ├─> check_password_hash()
              └─> Response 200 {user: {...}}
                    │
                    └─> session['user'] = user
                          │
                          └─> Redirect to /catalog
```

### Flujo 3: Ver Catálogo

```
Browser
  │
  └─> GET /catalog (Frontend)
        │
        └─> GET http://catalog:5002/catalog
              │
              └─> SELECT * FROM book (SQLite)
                    │
                    └─> Response 200 [books...]
                          │
                          └─> Render catalog.html
```

### Flujo 4: Crear Libro (CQRS)

```
Browser
  │
  └─> POST /add_book (Frontend)
        │
        └─> POST http://store:5000/books
              │
              ├─> INSERT INTO book (MySQL)
              │
              ├─> publish_event('book_created', book_data)
              │     │
              │     └─> RabbitMQ (book_events exchange)
              │           │
              │           └─> Catalog Consumer
              │                 │
              │                 └─> INSERT INTO book (SQLite)
              │
              └─> Response 201 {book}
                    │
                    └─> Flash "Libro agregado"
                          │
                          └─> Redirect to /my_books
```

### Flujo 5: Compra Completa

```
1. Iniciar Compra:
   Browser → POST /buy/<book_id> (Frontend)
     │
     ├─> GET http://store:5000/books/<book_id>
     │     └─> Validar stock disponible
     │
     ├─> session['current_purchase'] = {id, book_id, quantity, ...}
     │
     └─> Redirect to /payment/<purchase_id>

2. Pago:
   Browser → POST /payment/<purchase_id>
     │
     ├─> Validar purchase en session
     ├─> Guardar método de pago en session
     │
     └─> Redirect to /delivery/<purchase_id>

3. Entrega (CONFIRMAR - AQUÍ SE REDUCE STOCK):
   Browser → POST /delivery/<purchase_id>
     │
     ├─> GET http://store:5000/books/<book_id>
     │
     ├─> Calcular nuevo stock (stock - quantity)
     │
     ├─> PUT http://store:5000/books/<book_id>
     │     │
     │     └─> UPDATE book SET stock=? (MySQL)
     │           │
     │           └─> publish_event('book_updated', book_data)
     │                 │
     │                 └─> RabbitMQ → Catalog actualiza
     │
     ├─> session.pop('current_purchase')
     │
     └─> Redirect to /catalog (compra completada)
```

**Importante:** El stock NO se reduce en `/buy`, solo en `/delivery` al confirmar la entrega. Esto permite cancelar la compra sin afectar el inventario.

---

## API Reference

### Auth Service API

#### `POST /register`

**Request:**
```json
{
  "username": "string (required, unique)",
  "email": "string (required, unique)",
  "password": "string (required)"
}
```

**Response 201:**
```json
{
  "id": 1,
  "username": "john_doe",
  "email": "john@example.com"
}
```

**Errores:**
- `400`: Username/email ya existe o campos faltantes

---

#### `POST /login`

**Request:**
```json
{
  "email": "string (required)",
  "password": "string (required)"
}
```

**Response 200:**
```json
{
  "message": "logged_in",
  "user": {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  }
}
```

**Errores:**
- `400`: Campos faltantes
- `401`: Credenciales inválidas

---

#### `GET /users`

**Response 200:**
```json
[
  {
    "id": 1,
    "username": "john_doe",
    "email": "john@example.com"
  },
  {
    "id": 2,
    "username": "jane_smith",
    "email": "jane@example.com"
  }
]
```

---

### Catalog Service API

#### `GET /catalog`

**Response 200:**
```json
[
  {
    "id": 1,
    "title": "1984",
    "author": "George Orwell",
    "description": "Novela distópica",
    "price": 19.99,
    "stock": 10
  },
  {
    "id": 2,
    "title": "El Principito",
    "author": "Antoine de Saint-Exupéry",
    "description": "Fábula filosófica",
    "price": 15.99,
    "stock": 5
  }
]
```

---

### Store Service API

#### `POST /books`

**Request:**
```json
{
  "title": "string (required)",
  "author": "string",
  "description": "string",
  "price": 19.99,
  "stock": 10,
  "user_id": 1 (required)
}
```

**Response 201:**
```json
{
  "id": 3,
  "title": "Don Quijote",
  "author": "Miguel de Cervantes",
  "description": "Clásico español",
  "price": 25.99,
  "stock": 8,
  "user_id": 1
}
```

**Side Effect:** Publica evento `book_created` a RabbitMQ

---

#### `PUT /books/<id>`

**Request:**
```json
{
  "title": "string",
  "author": "string",
  "description": "string",
  "price": 29.99,
  "stock": 15
}
```

**Response 200:**
```json
{
  "id": 3,
  "title": "Don Quijote (Edición Especial)",
  "author": "Miguel de Cervantes",
  "description": "Clásico español - Nueva edición",
  "price": 29.99,
  "stock": 15,
  "user_id": 1
}
```

**Side Effect:** Publica evento `book_updated` a RabbitMQ

---

#### `DELETE /books/<id>`

**Response:** `204 No Content`

**Side Effect:** Publica evento `book_deleted` a RabbitMQ

---

#### `GET /books?user_id=<id>`

**Query Parameters:**
- `user_id` (opcional): Filtrar libros por usuario

**Response 200:**
```json
[
  {
    "id": 1,
    "title": "Mi Libro",
    "author": "Yo",
    "description": "Descripción",
    "price": 10.0,
    "stock": 5,
    "user_id": 1
  }
]
```

---

## Despliegue

### Requisitos Previos

- Docker 20.10+
- Docker Compose 2.0+
- 2GB RAM disponible
- Puertos libres: 5000, 5001, 5002, 5003, 3307, 5672, 15672

### Instalación Local

#### Paso 1: Clonar Repositorio

```bash
git clone https://github.com/jalopezg4/Top.Tel-P2.git
cd Top.Tel-P2
```

#### Paso 2: Construir y Levantar Servicios

```powershell
# Limpiar contenedores previos (opcional)
docker compose down -v

# Construir imágenes
docker compose build

# Levantar servicios en background
docker compose up -d

# Verificar estado
docker compose ps
```

**Output esperado:**
```
NAME                  STATUS    PORTS
top-tel-p2-auth       running   0.0.0.0:5001->5001/tcp
top-tel-p2-catalog    running   0.0.0.0:5002->5002/tcp
top-tel-p2-db         running   0.0.0.0:3307->3306/tcp
top-tel-p2-frontend   running   0.0.0.0:5000->5000/tcp
top-tel-p2-rabbitmq   running   0.0.0.0:5672->5672/tcp, 0.0.0.0:15672->15672/tcp
top-tel-p2-store      running   0.0.0.0:5003->5000/tcp
```

#### Paso 3: Verificar Logs

```powershell
# Logs de todos los servicios
docker compose logs

# Logs de un servicio específico
docker compose logs frontend

# Logs en tiempo real
docker compose logs -f store catalog
```

#### Paso 4: Acceder a la Aplicación

- **Frontend:** http://localhost:5000
- **RabbitMQ Management:** http://localhost:15672 (guest/guest)
- **Auth API:** http://localhost:5001
- **Catalog API:** http://localhost:5002
- **Store API:** http://localhost:5003

### Variables de Entorno

#### Frontend Gateway

```yaml
environment:
  - FLASK_ENV=development
  - AUTH_SERVICE_URL=http://auth:5001
  - CATALOG_SERVICE_URL=http://catalog:5002
  - STORE_SERVICE_URL=http://store:5000
```

#### Store Service

```yaml
environment:
  - FLASK_ENV=development
  - DATABASE_URL=mysql+pymysql://bookstore_user:bookstore_pass@db/bookstore
  - RABBITMQ_URL=amqp://rabbitmq
```

#### Catalog Service

```yaml
environment:
  - FLASK_ENV=development
  - RABBITMQ_URL=amqp://rabbitmq
```

### Comandos Útiles

**Reiniciar un servicio:**
```bash
docker compose restart frontend
```

**Reconstruir un servicio:**
```bash
docker compose up -d --build store
```

**Acceder a un contenedor:**
```bash
docker compose exec frontend sh
docker compose exec db mysql -u root -proot_pass
```

**Detener todo:**
```bash
docker compose down
```

**Detener y eliminar volúmenes (borra datos):**
```bash
docker compose down -v
```

---

## Testing

### Testing Manual (UI)

#### 1. Registro y Login

```
1. Abrir http://localhost:5000
2. Clic en "Registrarse"
3. Completar formulario:
   - Nombre: test_user
   - Email: test@example.com
   - Password: test123
4. Clic en "Registrarse"
5. Iniciar sesión con email/password
```

#### 2. Gestión de Libros

```
1. Login exitoso → Clic en "Mis Libros"
2. Clic en "Agregar Nuevo Libro"
3. Completar:
   - Título: Test Book
   - Autor: Test Author
   - Descripción: Test Description
   - Precio: 19.99
   - Stock: 10
4. Guardar
5. Verificar aparición en "Mis Libros"
6. Clic en "Editar" → Cambiar precio a 29.99
7. Guardar
8. Verificar actualización
```

#### 3. Verificar CQRS

```
1. Abrir en nueva pestaña: http://localhost:15672
2. Login: guest/guest
3. Ir a "Queues and Streams"
4. En ventana principal, agregar libro
5. En RabbitMQ, ver contador "Ready" incrementar/decrementar
6. Ir a http://localhost:5000/catalog
7. Verificar que el libro aparece (eventual consistency)
```

#### 4. Flujo de Compra

```
1. Ir a "Catálogo"
2. Seleccionar libro → Cantidad: 2
3. Clic en "Comprar"
4. Seleccionar método de pago (Credit Card)
5. Confirmar pago
6. Seleccionar proveedor de entrega (DHL)
7. Confirmar
8. Verificar mensaje "Compra completada"
9. Ir a "Catálogo" → Verificar stock reducido en 2
```

### Testing con CURL

#### Crear Usuario y Login

```powershell
# Registrar
curl -X POST http://localhost:5001/register `
  -H "Content-Type: application/json" `
  -d '{\"username\":\"curl_user\",\"email\":\"curl@test.com\",\"password\":\"pass123\"}'

# Login
curl -X POST http://localhost:5001/login `
  -H "Content-Type: application/json" `
  -d '{\"email\":\"curl@test.com\",\"password\":\"pass123\"}'
```

#### CRUD de Libros

```powershell
# Crear libro
curl -X POST http://localhost:5003/books `
  -H "Content-Type: application/json" `
  -d '{\"title\":\"Cien Años de Soledad\",\"author\":\"Gabriel García Márquez\",\"description\":\"Realismo mágico\",\"price\":29.99,\"stock\":5,\"user_id\":1}'

# Listar libros
curl http://localhost:5003/books

# Actualizar libro (ID 1)
curl -X PUT http://localhost:5003/books/1 `
  -H "Content-Type: application/json" `
  -d '{\"title\":\"Cien Años de Soledad\",\"author\":\"Gabriel García Márquez\",\"description\":\"Realismo mágico colombiano\",\"price\":35.99,\"stock\":10}'

# Eliminar libro
curl -X DELETE http://localhost:5003/books/1
```

#### Verificar Catálogo (CQRS)

```powershell
# Crear libro en Store
curl -X POST http://localhost:5003/books `
  -H "Content-Type: application/json" `
  -d '{\"title\":\"Test CQRS\",\"author\":\"Test\",\"description\":\"Test\",\"price\":10.0,\"stock\":5,\"user_id\":1}'

# Esperar 1-2 segundos
Start-Sleep -Seconds 2

# Consultar Catalog (debe aparecer)
curl http://localhost:5002/catalog
```

### Verificar Logs de Eventos

```powershell
# Ver eventos publicados (Store)
docker compose logs --tail=50 store | Select-String -Pattern "publish"

# Ver eventos consumidos (Catalog)
docker compose logs --tail=50 catalog | Select-String -Pattern "Processed|book_created|book_updated|book_deleted"
```

---

## Troubleshooting

### Problema: RabbitMQ Management no carga (ERR_EMPTY_RESPONSE)

**Causa:** RabbitMQ tarda ~2-3 minutos en iniciar completamente.

**Solución:**
```powershell
# Verificar logs
docker compose logs rabbitmq | Select-String -Pattern "Management plugin"

# Esperar hasta ver:
# "Management plugin: HTTP (non-TLS) listener started on port 15672"
# "Server startup complete"

# Luego acceder a http://localhost:15672
```

---

### Problema: Frontend no puede conectar con servicios

**Causa:** URLs de servicios incorrectas o servicios no iniciados.

**Solución:**
```powershell
# Verificar estado de servicios
docker compose ps

# Ver configuración del frontend
curl http://localhost:5000/debug

# Revisar logs
docker compose logs frontend
```

**Output esperado de `/debug`:**
```json
{
  "AUTH_SERVICE_URL": "http://auth:5001",
  "CATALOG_SERVICE_URL": "http://catalog:5002",
  "STORE_SERVICE_URL": "http://store:5000"
}
```

---

### Problema: Catálogo no se sincroniza con Store

**Causa:** RabbitMQ consumer no está activo o hay error en la conexión.

**Solución:**
```powershell
# Verificar logs de Catalog
docker compose logs catalog | Select-String -Pattern "consumer|RabbitMQ"

# Debe aparecer:
# "Started consuming book events"

# Verificar conexiones en RabbitMQ UI
# http://localhost:15672 → Connections
# Debe haber 2 conexiones: Store (publisher) y Catalog (consumer)
```

---

### Problema: Error al crear libro (500)

**Causa:** MySQL no está listo o falta `user_id` en request.

**Solución:**
```powershell
# Verificar MySQL
docker compose logs db | Select-String -Pattern "ready for connections"

# Verificar request incluye user_id
curl -X POST http://localhost:5003/books `
  -H "Content-Type: application/json" `
  -d '{\"title\":\"Test\",\"user_id\":1,\"price\":10.0,\"stock\":5}'
```

---

### Problema: Stock no se reduce al comprar

**Causa:** Flujo incorrecto - stock solo se reduce en `/delivery`, no en `/buy`.

**Verificación:**
1. Ir a Catálogo → Ver stock inicial (ej: 10)
2. Comprar libro (cantidad 2)
3. Ir a Payment → Confirmar
4. Ir a Delivery → **AQUÍ se reduce stock**
5. Volver a Catálogo → Stock debe ser 8

---

### Comandos de Diagnóstico

```powershell
# Ver todos los contenedores
docker ps -a

# Ver redes
docker network ls
docker network inspect top-tel-p2_bookstore_net

# Ver volúmenes
docker volume ls
docker volume inspect top-tel-p2_db_data

# Logs completos de un servicio
docker compose logs --tail=100 store > store_logs.txt

# Reiniciar todo limpiamente
docker compose down -v
docker system prune -f
docker compose up --build -d
```

---

## Métricas y Monitoreo

### RabbitMQ Monitoring

**Acceder a:** http://localhost:15672

**Métricas clave:**
- **Queues and Streams:** Mensajes en cola (Ready/Unacked)
- **Message rates:** Mensajes publicados/consumidos por segundo
- **Connections:** Conexiones activas de Store y Catalog
- **Channels:** Canales abiertos por servicio

### Logs de Aplicación

**Niveles de logging:**
- `INFO`: Eventos normales (publicación/consumo de eventos)
- `WARNING`: Problemas menores (login fallido)
- `ERROR`: Errores graves (conexión a RabbitMQ perdida)

**Ejemplo de logs importantes:**
```
store_service    | Publishing event: book_created for book_id=3
catalog_service  | Processed book_created event for book_id=3
rabbitmq         | Management plugin: HTTP listener started on port 15672
```

---

## Recursos Adicionales

### Documentación Oficial

- [Flask](https://flask.palletsprojects.com/)
- [SQLAlchemy](https://www.sqlalchemy.org/)
- [RabbitMQ](https://www.rabbitmq.com/documentation.html)
- [Docker Compose](https://docs.docker.com/compose/)
- [Pika (RabbitMQ Python Client)](https://pika.readthedocs.io/)

### Patrones Implementados

- **API Gateway Pattern:** Frontend Gateway
- **Database per Service:** Auth (SQLite), Catalog (SQLite), Store (MySQL)
- **CQRS:** Store (Command), Catalog (Query)
- **Event-Driven Architecture:** RabbitMQ Pub/Sub
- **Eventual Consistency:** Sincronización asíncrona

### Mejoras Futuras

1. **Autenticación JWT:** Implementar tokens en lugar de sesiones
2. **Service Discovery:** Consul/Eureka para registro dinámico
3. **Circuit Breaker:** Resilience4j para tolerancia a fallos
4. **Logging Centralizado:** ELK Stack (Elasticsearch, Logstash, Kibana)
5. **Métricas:** Prometheus + Grafana
6. **Orquestación:** Kubernetes con Helm Charts
7. **CI/CD:** GitHub Actions + Docker Registry
8. **Testing:** Pytest + Coverage

---

## Licencia

Este proyecto es el objetivo 4, Tops. Especiales en Telematica o Sistemas Distribuidos, como le quieran llamar.

---

**Última actualización:** Noviembre 2025  
**Versión:** 1.0.0 