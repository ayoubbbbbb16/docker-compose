# Proyecto S21sec: Documentación de Despliegue con Docker - Ayoub Eddahbi

---

## 1. Fundamentos Teóricos de la Contenedorización

### Arquitectura de Docker frente a Virtualización Tradicional
A diferencia de las máquinas virtuales clásicas, que requieren un hipervisor y un sistema operativo invitado completo, Docker utiliza una tecnología de aislamiento basada en el kernel del sistema operativo anfitrión. 

* **Eficiencia de Recursos:** Al compartir el kernel, los contenedores eliminan la sobrecarga de memoria y CPU que implica ejecutar múltiples instancias de sistemas operativos.
* **Aislamiento mediante Namespaces:** Docker emplea espacios de nombres para aislar aspectos del sistema como la red, los procesos y los puntos de montaje, garantizando que cada servicio opere en su propio entorno lógico.

### Diferenciación entre Imágenes y Contenedores
Es fundamental comprender la distinción operativa entre ambos conceptos para una gestión correcta del ciclo de vida de la aplicación:
1. **Imagen:** Se define como una plantilla inmutable de solo lectura que contiene el sistema de archivos, las bibliotecas y las dependencias necesarias.
2. **Contenedor:** Es una instancia operativa de una imagen. Añade una capa de escritura efímera sobre la imagen de base, permitiendo la ejecución de los procesos de la aplicación.

### Persistencia de Datos y Volatilidad
Por diseño, el sistema de archivos de un contenedor es efímero. Para aplicaciones que requieren persistencia, como el motor de base de datos MySQL de S21sec, se implementan:
* **Volúmenes Gestionados:** Directorios administrados por Docker para almacenar datos críticos fuera del ciclo de vida del contenedor.
* **Bind Mounts:** Mapeos directos entre rutas del sistema anfitrión y el contenedor, utilizados en este proyecto para el desarrollo del código fuente PHP.

---

## 2. Guía de Despliegue y Arquitectura del Caso Práctico

### Fase 1: Orquestación de Servicios (Docker Compose)
Para evitar la gestión manual de contenedores, se ha implementado Infraestructura como Código (IaC) mediante un archivo de configuración que define cuatro nodos de servicio interconectados en una red privada denominada "appnet":

| Servicio | Función Técnica | Puerto Host |
| :--- | :--- | :--- |
| **Nginx** | Servidor Web y Proxy Inverso | 89 |
| **PHP-FPM** | Procesamiento de scripts dinámicos | N/A (Interno) |
| **MySQL** | Motor de base de datos relacional | 3306 |
| **PhpMyAdmin**| Administración gráfica de base de datos | 8089 |

### Fase 2: Configuración de Red y Conectividad
En esta fase se resolvió el direccionamiento de red interno. En entornos de contenedores, la resolución de nombres se realiza mediante el motor DNS interno de Docker. 

* **Configuración de Aplicación:** Se modificó el archivo de conexión de la aplicación para que apuntara al nombre del servicio de base de datos en lugar de a la dirección de bucle local (127.0.0.1).
* **Protocolo FastCGI:** Se configuró el servidor Nginx para reenviar las peticiones con extensión .php al puerto 9000 del contenedor de procesamiento de aplicaciones.

### Fase 3: Ejecución y Resolución de Incidencias
El despliegue se inició mediante el comando de orquestación en segundo plano:

```bash
docker compose up -d
