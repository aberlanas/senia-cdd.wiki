# Certificados 

Los certificados del VPS del IES La Sénia están gestionados por CertBot.

## Instalación en Ubuntu

`sudo apt install certbot`

## Renovación de Certificados

Ejecutar el comando:

`sudo certbot renew --dry-run`

Para comprobar que todos los sitios Web configurados pueden actualizar su certificado.

En caso de que de error de plugin al ejecutar:

`sudo certbot renew --dry-run`

Comprobar que el módulo de CerBot para apache está instalado:

`sudo apt install python3-certbot-apache`

Por último ejecutar sin `--dry-run`. 