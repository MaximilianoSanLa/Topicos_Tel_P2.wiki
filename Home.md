# Bookstore Flask Application

Aplicación de librería desarrollada con Flask, MySQL y Docker.

## Requisitos previos

- Docker y Docker Compose instalados
- Servidor MySQL configurado
- Python 3.10+

## Configuración

1. Clona el repositorio:
```bash
git clone <tu-repositorio>
cd Topicos_Tel_P2
```

2. Crea el archivo `.env` basado en `.env.example`:
```bash
cp .env.example .env
```

3. Edita el archivo `.env` con tus credenciales:
```bash
nano .env
```

## Configuración de la Base de Datos

### En el servidor MySQL (172.31.25.142):

1. Conéctate al servidor MySQL:
```bash
ssh ubuntu@172.31.25.142
```

2. Configura MySQL:
```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Cambia:
```
bind-address = 0.0.0.0
```

3. Reinicia MySQL:
```bash
sudo systemctl restart mysql
```

4. Crea la base de datos y usuario:
```bash
sudo mysql
```
```sql
CREATE DATABASE bookstore;
CREATE USER 'bookstore_user'@'%' IDENTIFIED BY 'bookstore_pass';
GRANT ALL PRIVILEGES ON bookstore.* TO 'bookstore_user'@'%';
FLUSH PRIVILEGES;
EXIT;
```

### Configuración de Security Groups en AWS:

**Servidor Flask (172.31.31.7):**
- Puerto 5000: TCP desde 0.0.0.0/0 o tu IP
- Puerto 22: SSH

**Servidor MySQL (172.31.25.142):**
- Puerto 3306: TCP desde 172.31.31.7/32
- Puerto 22: SSH

## Despliegue

1. Construye y levanta los contenedores:
```bash
docker-compose -f docker-compose.prod.yml up --build -d
```

2. Verifica el estado:
```bash
docker-compose -f docker-compose.prod.yml ps
```

3. Monitorea los logs:
```bash
docker-compose -f docker-compose.prod.yml logs -f
```

## Acceso a la aplicación

La aplicación estará disponible en:
```
http://<IP-PUBLICA-DEL-SERVIDOR>:5000
```

Para obtener tu IP pública:
```bash
curl ifconfig.me
```

## Comandos útiles

### Detener la aplicación:
```bash
docker-compose -f docker-compose.prod.yml down
```

### Reconstruir y reiniciar:
```bash
docker-compose -f docker-compose.prod.yml up --build -d
```

### Ver logs en tiempo real:
```bash
docker-compose -f docker-compose.prod.yml logs -f
```

### Limpiar el sistema Docker:
```bash
docker system prune -f
```

## Estructura del proyecto
```
Topicos_Tel_P2/
├── app.py                      # Archivo principal de la aplicación
├── extensions.py               # Extensiones de Flask (db, login_manager)
├── requirements.txt            # Dependencias de Python
├── Dockerfile                  # Configuración de Docker
├── docker-compose.prod.yml     # Configuración de Docker Compose
├── .env                        # Variables de entorno (no incluido en git)
├── .env.example               # Ejemplo de variables de entorno
├── .gitignore                 # Archivos ignorados por git
├── models/                     # Modelos de la base de datos
│   ├── user.py
│   ├── book.py
│   └── delivery.py
├── controllers/                # Controladores (blueprints)
│   ├── auth_controller.py
│   ├── book_controller.py
│   ├── purchase_controller.py
│   ├── payment_controller.py
│   ├── delivery_controller.py
│   └── admin_controller.py
└── templates/                  # Plantillas HTML
    └── home.html
```

## Solución de problemas

### Error de conexión a MySQL:
```bash
# Verificar conectividad
mysql -h 172.31.25.142 -u bookstore_user -p

# Verificar que MySQL esté escuchando
ssh ubuntu@172.31.25.142
sudo netstat -tlnp | grep mysql
```

### Contenedor se reinicia constantemente:
```bash
# Ver logs detallados
docker-compose -f docker-compose.prod.yml logs -f flaskapp
```

## Licencia

[Especifica tu licencia aquí]

## Autor

[Tu nombre]
