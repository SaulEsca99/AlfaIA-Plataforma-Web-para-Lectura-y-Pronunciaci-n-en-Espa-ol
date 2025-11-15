# 🧠 AlfaIA – Plataforma Web para Lectura y Pronunciación en Español
## Desarrollo Web · Aplicaciones con Python

**Autores:**  
* Escamilla Lazcano Saúl  
* Valencia Hernandez Kevin Guadalupe  

[![Python](https://img.shields.io/badge/Backend-Python%203.8%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Framework-Flask-black.svg)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/Base%20de%20Datos-MySQL-orange.svg)](https://www.mysql.com/)
[![Audio](https://img.shields.io/badge/Procesamiento-FFmpeg%20%7C%20Audio-lightgrey.svg)](https://ffmpeg.org/)

---

## 🚀 Descripción General del Proyecto

**AlfaIA** es una aplicación web diseñada para apoyar el **aprendizaje de lectura y pronunciación en español**.  
La plataforma combina:

- Un backend en **Flask**.
- Persistencia de datos con **MySQL**.
- Módulos de **procesamiento de audio** (vía FFmpeg y Python) para analizar grabaciones del usuario.

Entre sus objetivos están:

- Proponer **ejercicios interactivos** de lectura y pronunciación.
- Registrar el **progreso de cada usuario**.
- Ofrecer **retroalimentación automática** basada en el análisis de audio.

El proyecto está orientado a servir como base para sistemas educativos inteligentes y asistentes de lectura en español.

---

## 🧱 1. Estructura del Proyecto

Vista general simplificada del repositorio:


### Componentes principales

- **`AlfaIA/AlfaIA/app.py`**  
  Punto de entrada de la aplicación Flask. Configura rutas, inicia el servidor y conecta con los módulos principales.

- **`AlfaIA/AlfaIA/modules/`**  
  Contiene la lógica de negocio y utilidades:
  - `auth.py`: Autenticación y manejo de sesiones (login, registro, etc.).
  - `database.py` / `database_manager.py`: Conexión a MySQL y operaciones sobre la base de datos.
  - `ejercicios_lectura.py`, `generador_ejercicios.py`, `juegos_interactivos.py`: Lógica de ejercicios y juegos.
  - `procesarAudio.py`: Procesamiento y análisis de las grabaciones de audio del usuario.
  - `progreso_usuario.py`, `retroalimentacion.py`: Seguimiento de progreso y generación de feedback.
  - `config.py`, `utils.py`: Configuración y funciones auxiliares.

- **`AlfaIA/AlfaIA/templates/`**  
  Plantillas HTML (Jinja2) para las vistas:
  - Pantallas de login/registro.
  - Dashboard, perfil, progreso, ejercicios, juegos, etc.

- **`AlfaIA/AlfaIA/static/`**  
  Recursos estáticos:
  - CSS (temas y estilos).
  - JS del lado del cliente.
  - Imágenes y recursos visuales.

- **`AlfaIA/AlfaIA/database_structure.sql`**  
  Script SQL para crear la base de datos y sus tablas (usuarios, ejercicios, progreso, logros, etc.).

---

## ⚙️ 2. Requisitos Técnicos

Para ejecutar AlfaIA necesitas:

- **Python 3.8 o superior**  
- **MySQL Server** (instancia local o remota)  
- **FFmpeg** (disponible en el PATH del sistema para procesar audio)  

Además, las dependencias de Python se instalan desde `requirements.txt`.

---

## 📦 3. Instalación

1. **Clonar el repositorio**

   ```bash
   git clone <url-del-repo>
   cd AlfaIA-main
   ```

2. **Instalar dependencias de Python**

   Desde la raíz del proyecto:

   ```bash
   pip install -r AlfaIA/AlfaIA/requirements.txt
   ```

3. **Crear la base de datos en MySQL**

   Ejecuta el script SQL (ajusta usuario y contraseña):

   ```bash
   mysql -u <usuario> -p < AlfaIA/AlfaIA/database_structure.sql
   ```

4. **Configurar credenciales de base de datos**

   Edita el archivo de configuración (por ejemplo):

   ```text
   AlfaIA/AlfaIA/modules/database.py
   ```
   para que apunte a tu host, usuario, contraseña y nombre de base de datos correctos.

5. **Instalar FFmpeg**

   Asegúrate de que FFmpeg esté instalado y accesible desde la línea de comandos:

   ```bash
   ffmpeg -version
   ```

---

## ▶️ 4. Ejecución de la Aplicación

Desde la raíz del proyecto:


Por defecto, el servidor Flask se iniciará en:


Luego podrás:

- Registrarte o iniciar sesión.
- Acceder a los módulos de lectura, pronunciación, juegos y ejercicios.
- Ver tu progreso y retroalimentación.

---

## 🎧 5. Manejo de Audio y Archivos Temporales

- Las grabaciones de los usuarios se guardan en:

  ```text
  AlfaIA/AlfaIA/uploads/
  ```

- Esta carpeta puede **limpiarse sin riesgo** cuando sea necesario (solo contiene archivos generados durante el uso).

- Si FFmpeg o las librerías de audio no están correctamente instaladas, la aplicación puede ejecutarse en un **modo demo** con funcionalidades limitadas de análisis de audio.

---

## 🔮 6. Posibles Mejoras Futuras

Algunas líneas de trabajo para extender AlfaIA:

1. **Comparación automática con audio de referencia**  
   - Métricas de similitud de pronunciación.  
   - Análisis de ritmo, entonación y pausas.

2. **Gamificación avanzada**  
   - Sistema de logros y recompensas más completo.  
   - Tablas de clasificación entre usuarios.

3. **Panel docente**  
   - Vista para profesores con estadísticas de grupos.  
   - Creación de listas de ejercicios personalizadas.

4. **Internacionalización y accesibilidad**  
   - Soporte para otros idiomas de interfaz.  
   - Mejoras de accesibilidad (lectores de pantalla, navegación por teclado).

5. **Despliegue en producción**  
   - Uso de Gunicorn / uWSGI + Nginx.  
   - Contenedores Docker y orquestación.

---

## 📚 Objetivo Académico

Este proyecto demuestra competencias en:

- Desarrollo de aplicaciones web con **Flask** (enrutamiento, plantillas, sesiones).  
- Diseño y uso de una base de datos **MySQL** para autenticar usuarios y registrar progreso.  
- Integración de **procesamiento de audio** mediante FFmpeg y Python para crear ejercicios de pronunciación.  
- Organización modular de un proyecto realista y escalable en **Python**.
