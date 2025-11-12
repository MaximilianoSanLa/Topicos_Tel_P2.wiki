# Bookstore Flask Application



# Objetivo 1

## Requisitos previos

- Docker y Docker Compose instalados
- Servidor MySQL configurado
- Python 3.10+

## Configuración MV de la APP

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

Para Objetivo 1 y en los demás Objetivos cambia 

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

# Objetivo 4

EKS.

Se crea una imagen de docker (link al repositorio: https://hub.docker.com/r/sammy0/p2tele)

se crea un cluster de eks al que sube la imagen, este se la manda a sus nodos los cuales corren los procesos de la imagen de forma distribuida.
```
Dockerfile usada:

# Usa una imagen oficial de Python
FROM python:3.10-slim

# Establece el directorio de trabajo
WORKDIR /app

# Copia los archivos al contenedor
COPY . .

# Instala las dependencias
RUN pip install --no-cache-dir -r requirements.txt

# Expone el puerto 5000 para Flask
EXPOSE 5000

# Comando para correr la app
CMD ["python", "app.py"]
```


