

# Grabador de Streams RTSP

Esta es una solución basada en Docker y Docker Compose para grabar 5 flujos RTSP utilizando FFmpeg y scripts de Bash. Proporciona la siguiente funcionalidad:

## Grabación

- Grabar cada flujo en clips de 10 minutos

## Fusión

- Al final del día, los clips se fusionarán en un solo video de 24 horas

## Timelapse

- Crear un video timelapse del material grabado del día anterior

## Gestión del Espacio en Disco

- Limpiar los videos grabados antiguos si el espacio en disco está bajo

## Primeros Pasos

1. Asegúrate de tener [Docker](https://www.docker.com/) y [Docker Compose](https://docs.docker.com/compose/) instalados.
2. Actualiza las URL de los flujos RTSP en el archivo de configuración `docker-compose.yml`.
3. Ejecuta `docker-compose up -d` para iniciar los contenedores de grabación y fusión.
4. Los videos grabados se guardarán en el directorio `output`.

## Imágenes

- recorder: contenedor que graba los flujos RTSP
- merger: contenedor que ejecuta un cronjob al final del día para fusionar los clips y crear un video timelapse

## Solución de Problemas

- Si encuentras algún problema al ejecutar los contenedores, puedes revisar los logs ejecutando `docker logs [container-name]`.
- Si sigues teniendo problemas, por favor abre un issue en la página de Github del proyecto.

## Contribuir

Si deseas contribuir a este proyecto, puedes hacer un fork y enviar un pull request.

## Licencia

Este proyecto está licenciado bajo la [Licencia MIT](https://opensource.org/licenses/MIT).
