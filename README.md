# Kolosan
Esto es un repositorio para aprender nix, voy a intentar seguir el tutorial de aprendizaje.

## Odoo ERP con Docker Compose

Este repositorio incluye una configuración de Docker Compose para ejecutar Odoo ERP localmente.

### Requisitos previos

- Docker instalado
- Docker Compose instalado

### Cómo ejecutar Odoo

1. Clona este repositorio:
   ```bash
   git clone https://github.com/mekendo/Kolosan.git
   cd Kolosan
   ```

2. Inicia los contenedores:
   ```bash
   docker-compose up -d
   ```

3. Accede a Odoo en tu navegador:
   ```
   http://localhost:8069
   ```

4. En la primera ejecución, Odoo te pedirá que crees una nueva base de datos:
   - **Master Password**: admin (por defecto)
   - **Database Name**: nombre que desees (ej: odoo_db)
   - **Email**: tu correo electrónico
   - **Password**: contraseña de administrador
   - **Language**: Español
   - **Country**: tu país

### Comandos útiles

- **Ver logs**: `docker-compose logs -f`
- **Detener los contenedores**: `docker-compose stop`
- **Iniciar los contenedores**: `docker-compose start`
- **Reiniciar los contenedores**: `docker-compose restart`
- **Detener y eliminar los contenedores**: `docker-compose down`
- **Detener y eliminar los contenedores y volúmenes**: `docker-compose down -v` (esto eliminará todos los datos)

### Configuración

La configuración de Docker Compose incluye:

- **Odoo 17.0**: La última versión estable de Odoo
- **PostgreSQL 15**: Base de datos para Odoo
- **Puerto 8069**: Puerto web de Odoo
- **Volúmenes persistentes**: Los datos se guardan en volúmenes Docker para persistencia

### Personalización

Puedes personalizar la configuración:

1. **Cambiar la versión de Odoo**: Modifica `image: odoo:17.0` en `docker-compose.yml`
2. **Agregar módulos personalizados**: Coloca tus módulos en la carpeta `./addons`
3. **Configuración personalizada**: Coloca tu archivo de configuración en `./config`

### Nota de Seguridad

⚠️ **Importante**: Esta configuración usa credenciales por defecto para facilitar el desarrollo local. 
**NO uses esta configuración en producción sin cambiar las contraseñas** en `docker-compose.yml` o usando variables de entorno.

