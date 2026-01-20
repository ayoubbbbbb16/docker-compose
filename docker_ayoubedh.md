# Proyecto S21sec: Despliegue con Docker - Ayoub Eddahbi 

---

## 1. Fundamentos Teóricos

### Contenedores y Diferencias Clave
Los contenedores son paquetes ligeros que garantizan que una aplicación se ejecute igual en cualquier entorno.

* **Docker vs LXC:** Mientras que LXC simula un sistema operativo completo, **Docker aisla procesos individuales**, siendo mucho más eficiente.
* **Imagen vs Contenedor:** * **Imagen:** El "plano" o plantilla estática.
    * **Contenedor:** La instancia viva y en ejecución.



### 💾 Persistencia y Ventajas
Docker es **volátil** por naturaleza (los datos se pierden al borrar el contenedor). Para solucionar esto, implementamos:

1. **Volúmenes:** Para persistencia de bases de datos y archivos web.
2. **Portabilidad:** Despliegue rápido en cualquier servidor Linux.
3. **Escalabilidad:** Facilidad para añadir microservicios.

---

## 2. Guía de Despliegue (Caso Práctico)

###  Fase 1: Definición de la Infraestructura
Utilizamos un orquestador para gestionar cuatro servicios críticos en una red interna llamada `appnet`:

| Servicio | Imagen | Puerto | Descripción |
| :--- | :--- | :--- | :--- |
| **Nginx** | `nginx:latest` | `89` | Servidor web con volúmenes vinculados. |
| **PHP** | `php:fpm` | - | Procesador de scripts dinámicos. |
| **MySQL** | `mysql:8.0` | `3306` | Base de datos con persistencia. |
| **PhpMyAdmin**| `phpmyadmin` | `8089` | Gestión visual de la DB. |



### 🛠️ Fase 2: Configuración y Código
Durante esta fase, se realizaron ajustes críticos para la comunicación entre servicios:

* **Modificación de `conexion.php`:**
  ```php
  // Se cambió 'localhost' por el nombre del servicio en Docker
  $servidor = "miAppMySQL";
