# 🚀 CI/CD Demo con GitHub Actions

Demo de implementación de CI/CD usando GitHub Actions, Spring Boot y Docker.

## 📋 Descripción

Este proyecto demuestra un pipeline completo de CI/CD que incluye:

### **CI - Continuous Integration:**
- ✅ Verificación de calidad de código con Checkstyle
- 🧪 Ejecución de tests automatizados
- 📦 Build del proyecto

### **CD - Continuous Deployment:**
- 🐳 Construcción de imagen Docker
- 🔄 Despliegue automático en VPS
- 🛑 Detención del contenedor anterior
- 🚀 Inicio del nuevo contenedor con los cambios

## 🛠️ Endpoints Disponibles

- **GET** `/api/health` - Estado de la aplicación
- **GET** `/api/hello` - Mensaje de bienvenida
- **GET** `/api/info` - Información de la aplicación

## 📦 Requisitos

- Java 21
- Maven 3.9+
- Docker y Docker Compose
- VPS con acceso SSH (para CD)

## 🏃‍♂️ Ejecución Local

### Con Maven:
```bash
mvn spring-boot:run
```

### Con Docker:
```bash
docker-compose up --build
```

La aplicación estará disponible en: `http://localhost:8080`

## 🔧 Configuración de GitHub Secrets

Para que el pipeline de CD funcione, necesitas configurar los siguientes secrets en tu repositorio de GitHub:

1. Ve a tu repositorio en GitHub
2. Settings → Secrets and variables → Actions → New repository secret

### Secrets requeridos:

| Secret | Descripción | Ejemplo |
|--------|-------------|---------|
| `VPS_HOST` | IP o dominio de tu VPS | `192.168.1.100` o `example.com` |
| `VPS_USERNAME` | Usuario SSH del VPS | `ubuntu` o `root` |
| `VPS_SSH_KEY` | Clave privada SSH | Contenido de tu archivo `id_rsa` |
| `VPS_PORT` | Puerto SSH (opcional) | `22` (default) |

### Secrets opcionales (si usas Docker Hub):
| Secret | Descripción |
|--------|-------------|
| `DOCKER_USERNAME` | Usuario de Docker Hub |
| `DOCKER_PASSWORD` | Contraseña/Token de Docker Hub |

## 🖥️ Configuración del VPS

### 1. Preparar el VPS:

```bash
# Conectarse al VPS
ssh usuario@tu-vps-ip

# Instalar Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Instalar Docker Compose
sudo apt-get update
sudo apt-get install docker-compose-plugin

# Agregar usuario al grupo docker
sudo usermod -aG docker $USER
```

### 2. Clonar el repositorio en el VPS:

```bash
# Crear directorio
mkdir -p ~/cicd-demo
cd ~/cicd-demo

# Clonar repositorio
git clone https://github.com/TU-USUARIO/TU-REPO.git .

# Configurar Git (si es repositorio privado)
git config credential.helper store
```

### 3. Generar SSH Key para GitHub Actions:

```bash
# En tu máquina local
ssh-keygen -t rsa -b 4096 -C "github-actions"

# Copiar la clave pública al VPS
ssh-copy-id -i ~/.ssh/id_rsa.pub usuario@tu-vps-ip

# Copiar el contenido de la clave privada para GitHub Secrets
cat ~/.ssh/id_rsa
```

## 🔄 Flujo del Pipeline

```mermaid
graph LR
    A[Push to main] --> B[CI: Checkstyle]
    B --> C[CI: Tests]
    C --> D[CI: Build]
    D --> E{Tests OK?}
    E -->|Yes| F[CD: Deploy to VPS]
    E -->|No| G[Pipeline fails]
    F --> H[Stop old container]
    H --> I[Pull changes]
    I --> J[Build new image]
    J --> K[Start new container]
    K --> L[Health check]
```

## 📊 Verificación del Pipeline

1. **Ver el estado del pipeline:**
   - Ve a la pestaña "Actions" en tu repositorio de GitHub
   - Verás cada ejecución con sus jobs (CI, CD, Notify)

2. **Verificar en el VPS:**
```bash
# Ver contenedores corriendo
docker ps

# Ver logs del contenedor
docker logs cicd-demo-app

# Verificar el endpoint
curl http://localhost:8080/api/health
```

3. **Acceder a la aplicación:**
```bash
# Desde internet (reemplaza con tu IP/dominio)
curl http://tu-vps-ip:8080/api/health
```

## 🧪 Tests

Ejecutar tests localmente:
```bash
mvn test
```

Verificar calidad de código:
```bash
mvn checkstyle:check
```

## 🐛 Troubleshooting

### El contenedor no inicia:
```bash
docker logs cicd-demo-app
docker-compose logs
```

### Problemas de permisos en VPS:
```bash
sudo chown -R $USER:$USER ~/cicd-demo
```

### Pipeline falla en CD:
- Verificar que los secrets estén correctamente configurados
- Verificar conectividad SSH al VPS
- Revisar logs en Actions de GitHub

## 📝 Notas Importantes

- El pipeline de CD solo se ejecuta en push a `main`
- Los tests deben pasar para que se ejecute el CD
- El contenedor anterior se detiene automáticamente antes de crear uno nuevo
- Se hace limpieza de imágenes antiguas para ahorrar espacio

## 🎓 Conceptos Demostrados

### CI (Continuous Integration):
- Automatización de tests
- Verificación de calidad de código
- Build automático
- Reporte de tests

### CD (Continuous Deployment):
- Despliegue automático
- Gestión de contenedores
- Zero-downtime deployment
- Rollback automático en caso de fallo

## 🤝 Contribuir

1. Fork el proyecto
2. Crea una rama (`git checkout -b feature/mejora`)
3. Commit tus cambios (`git commit -m 'Agregar mejora'`)
4. Push a la rama (`git push origin feature/mejora`)
5. Abre un Pull Request

## 📄 Licencia

Este proyecto es de código abierto y está disponible bajo la licencia MIT.

---

**¡Hecho con ❤️ para demostrar CI/CD!**
