# Prueba de Concepto: Libro de Visitas

Este proyecto es una aplicación sencilla de libro de visitas construida con Laravel 12. Permite a los usuarios enviar su nombre y un mensaje, los cuales se almacenan en una base de datos. La aplicación también muestra una lista paginada de todos los mensajes enviados.

## Características

- Formulario fácil de usar para enviar nombre y mensaje.
- Almacena los mensajes de los visitantes en una base de datos.
- Muestra una lista paginada de mensajes.
- Diseño simple y limpio.

## Requisitos

- PHP >= 8.0
- Composer
- Laravel 12
- Una base de datos (MySQL, SQLite, etc.)

## Instalación

1. Clona el repositorio:

   ```
   git clone <repository-url>
   ```

2. Navega al directorio del proyecto:

   ```
   cd visitor-log-poc
   ```

3. Instala las dependencias:

   ```
   composer install
   ```

4. Configura tu archivo `.env`:

   ```
   cp .env.example .env
   ```

   Actualiza la configuración de la base de datos en el archivo `.env`.

5. Ejecuta las migraciones para crear las tablas necesarias:

   ```
   php artisan migrate
   ```

6. Inicia el servidor de desarrollo:

   ```
   php artisan serve
   ```

7. Accede a la aplicación en tu navegador en `http://localhost:8000`.

## Uso

- Navega a la página del libro de visitas para enviar tu nombre y mensaje.
- Después de enviar, el mensaje se guardará y se mostrará en una lista paginada debajo del formulario.

## Licencia

Este proyecto es de código abierto y está disponible bajo