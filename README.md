# Resonant Disk - PuppyCare Website

Sitio web estático para tienda de mascotas, desarrollado con HTML, CSS y JavaScript.

## 🐶 Descripción
Página web moderna para una tienda de cuidado de mascotas con diseño responsive y animaciones.

## 🚀 Deployment con Docker

### Requisitos
- Docker
- Docker Compose

### Ejecución Local

1. **Construir y correr el contenedor:**
```bash
docker-compose up -d
```

2. **Acceder al sitio:**
Abrir en el navegador: `http://localhost:8080`

3. **Detener el contenedor:**
```bash
docker-compose down
```

### Comandos Útiles

```bash
# Ver logs del contenedor
docker-compose logs -f

# Reconstruir la imagen
docker-compose up -d --build

# Ver contenedores en ejecución
docker ps

# Detener y eliminar contenedor
docker-compose down
```

---

## 🌐 Deployment en AWS EC2

### 1. Conectarse a la instancia EC2
```bash
ssh -i "tu-llave.pem" ec2-user@tu-ip-publica
```

### 2. Instalar Docker (si no está instalado)
```bash
# Actualizar sistema
sudo yum update -y

# Instalar Docker
sudo yum install docker -y

# Iniciar servicio Docker
sudo systemctl start docker
sudo systemctl enable docker

# Agregar usuario al grupo docker
sudo usermod -a -G docker ec2-user

# Instalar Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Reiniciar sesión para aplicar permisos
exit
```

### 3. Clonar el repositorio
```bash
git clone https://github.com/luizapata190/resonant-disk.git
cd resonant-disk
```

### 4. Ejecutar la aplicación
```bash
docker-compose up -d
```

### 5. Configurar Security Group en AWS
- Abrir puerto **8080** en el Security Group de la instancia EC2
- Tipo: Custom TCP
- Puerto: 8080
- Origen: 0.0.0.0/0 (o tu IP específica)

### 6. Acceder al sitio
```
http://tu-ip-publica-ec2:8080
```

---

## 📝 Actualizar la aplicación en AWS

```bash
# Conectarse a EC2
ssh -i "tu-llave.pem" ec2-user@tu-ip-publica

# Ir al directorio del proyecto
cd resonant-disk

# Obtener últimos cambios
git pull origin main

# Reconstruir y reiniciar contenedor
docker-compose up -d --build
```

---

## 🛠️ Tecnologías
- HTML5
- CSS3
- JavaScript
- Docker
- Nginx

## 📦 Estructura del Proyecto
```
resonant-disk/
├── index.html           # Página principal
├── style.css            # Estilos
├── script.js            # JavaScript
├── hero_puppies.png     # Imagen hero
├── puppycare_logo.png   # Logo
├── Dockerfile           # Configuración Docker
├── docker-compose.yml   # Docker Compose
└── README.md            # Este archivo
```

## 📄 Licencia
Proyecto de demostración
