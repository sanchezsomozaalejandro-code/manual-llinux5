# Manual Básico de LINUX
Este repositorio contiene documentacion basica sobre administración de sistemas Linux
## Contenidos 
-Gestión de usuarios
-Permisos
-Redes
-Servicios
## Comandos utiles
Para consultar la configuración de red
```
bash
ip addr
```
Para comprobar la conectividad
```
bash
ping 8.8.8.8
```
# Gestion de servicios 
```
bash
systemctl status nombre-servicio
sudo systemctl restart nombre-servicio
```
# Gestión de usuarios
```
bash 
sudo adduser -m 
sudo deluser 
```
## Información del proyecto
Esta documentación se ha realizado utilizando Markdown.
El control de versiones se realiza mediante Git y el repositorio remoto se encuentra alojado en GitHub
## Proximas mejoras 
Permisos de archivos y gestión de paquetes
``` 
bahs
chmod
chown
apt update
apt install
``` 
# Recomendaciones de seguridad
* Mantener el sistema actualizado para corregir fallos 
```
bash
sudo apt update
sudo apt upgrade
``` 
* No tocar como root
* Usar contraseñas seguras
