# Bitácora Semana 04 - Sesión 08

Código: A01 (reemplazar)
Entorno: Ubuntu WSL2 / VM
Estado: ejecutado / parcial / pendiente
Caso simulado de Tiendas Mass, Perú.

## Ejercicio 1: Comprobar nombres antes de crear

### Antes

Describir estado inicial y predicción.
Se espera que no existan las cuentas ucps_caja_s04 y ucps_audit_s04, el grupo ucps_s04 ni el directorio /srv/ucps-s04.

### Comandos y salida real

```text
Comando: getent passwd ucps_caja_s04
Salida: (Sin salida: no existe la cuenta)
```

```text
Comando: getent passwd ucps_audit_s04
Salida: (Sin salida: no existe la cuenta)
```

```text
Comando: getent group ucps_s04
Salida: (Sin salida: no existe el grupo)
```

```text
Comando: ls -ld /srv/ucps-s04
Salida:
ls: cannot access '/srv/ucps-s04': No such file or directory
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
Las consultas solo comprueban si los nombres existen; no crean ni modifican cuentas o archivos.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Se espera que getent no muestre coincidencias y ls informe que la carpeta no existe. Si aparece una entrada o el directorio, detenerse y consultar al docente.

## Ejercicio 2: Crear usuarios y grupo; comprobar con id

### Antes

Describir estado inicial y predicción.
Las cuentas y el grupo no existen. Se espera crear dos cuentas sin contraseña habilitada y un grupo separado, sin agregar usuarios al grupo de trabajo todavía.

### Comandos y salida real

```text
Comando: sudo groupadd ucps_s04
Salida: (Sin salida)
```

```text
Comando: sudo adduser --disabled-password --gecos "" ucps_caja_s04
Salida:
info: Adding user `ucps_caja_s04' ...
info: Selecting UID/GID from range 1000 to 59999 ...
info: Adding new group `ucps_caja_s04' (1002) ...
info: Adding new user `ucps_caja_s04' (1002) with group `ucps_caja_s04 (1002)' ...
info: Creating home directory `/home/ucps_caja_s04' ...
info: Copying files from `/etc/skel' ...
info: Adding new user `ucps_caja_s04' to supplemental / extra groups `users' ...
info: Adding user `ucps_caja_s04' to group `users' ...
```

```text
Comando: sudo adduser --disabled-password --gecos "" ucps_audit_s04
Salida:
info: Adding user `ucps_audit_s04' ...
info: Selecting UID/GID from range 1000 to 59999 ...
info: Adding new group `ucps_audit_s04' (1003) ...
info: Adding new user `ucps_audit_s04' (1003) with group `ucps_audit_s04 (1003)' ...
info: Creating home directory `/home/ucps_audit_s04' ...
info: Copying files from `/etc/skel' ...
info: Adding new user `ucps_audit_s04' to supplemental / extra groups `users' ...
info: Adding user `ucps_audit_s04' to group `users' ...
```

```text
Comando: id ucps_caja_s04
Salida:
uid=1002(ucps_caja_s04) gid=1002(ucps_caja_s04) groups=1002(ucps_caja_s04),100(users)
```

```text
Comando: id ucps_audit_s04
Salida:
uid=1003(ucps_audit_s04) gid=1003(ucps_audit_s04) groups=1003(ucps_audit_s04),100(users)
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
Se espera que ambas cuentas dispongan de su grupo principal y directorio personal, pero ninguna pertenezca todavía a ucps_s04.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Comprobar que id identifique cada usuario y que ucps_s04 no figure en sus grupos. Conservar las cuentas para las pruebas posteriores; no otorgarles sudo.

## Ejercicio 3: Agregar caja al grupo y comparar con audit

### Antes

Describir estado inicial y predicción.
Ningún usuario pertenece al grupo ucps_s04. Se espera autorizar únicamente a ucps_caja_s04.

### Comandos y salida real

```text
Comando: sudo usermod -aG ucps_s04 ucps_caja_s04
Salida: (Sin salida)
```

```text
Comando: id ucps_caja_s04
Salida:
uid=1002(ucps_caja_s04) gid=1002(ucps_caja_s04) groups=1002(ucps_caja_s04),100(users),1001(ucps_s04)
```

```text
Comando: id ucps_audit_s04
Salida:
uid=1003(ucps_audit_s04) gid=1003(ucps_audit_s04) groups=1003(ucps_audit_s04),100(users)
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
ucps_caja_s04 pasa a pertenecer al grupo suplementario ucps_s04. ucps_audit_s04 continúa fuera. La opción -aG conserva los grupos suplementarios anteriores al agregar el nuevo.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Comprobar que ucps_s04 aparezca únicamente en la salida de id de caja. Mantener esta configuración para las pruebas.

## Ejercicio 4: Preparar carpeta 770 y reporte 660

### Antes

Describir estado inicial y predicción.
El reporte de la sesión 07 existe en el directorio personal. Se espera crear un directorio compartido de laboratorio accesible para root y el grupo ucps_s04.

### Comandos y salida real

```text
Comando: sudo mkdir /srv/ucps-s04
Salida: (Sin salida)
```

```text
Comando: sudo chown root:ucps_s04 /srv/ucps-s04
Salida: (Sin salida)
```

```text
Comando: sudo chmod 770 /srv/ucps-s04
Salida: (Sin salida)
```

```text
Comando: sudo cp ~/ucps-s04/reporte.txt /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: sudo chown root:ucps_s04 /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: sudo chmod 660 /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: sudo ls -ld /srv/ucps-s04
Salida:
drwxrwx--- 2 root ucps_s04 4096 Dec 22 23:05 /srv/ucps-s04
```

```text
Comando: sudo ls -l /srv/ucps-s04/reporte.txt
Salida:
-rw-rw---- 1 root ucps_s04 33 Dec 22 23:05 /srv/ucps-s04/reporte.txt
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
La carpeta queda con modo 770: propietario y grupo pueden listar, modificar entradas y atravesarla; otros no tienen acceso. El reporte queda con modo 660: propietario y grupo pueden leer y escribir, otros no.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Verificar propietario root, grupo ucps_s04 y modos drwxrwx--- y -rw-rw----. Si la ruta de origen de la sesión 07 fue distinta, ajustar cp. No se requiere restaurar.

## Ejercicio 5: Contrastar lectura y escritura con ambas cuentas

### Antes

Describir estado inicial y predicción.
Caja pertenece al grupo autorizado y audit no. Se espera que caja pueda leer y escribir en el reporte y que audit no pueda acceder.

### Comandos y salida real

```text
Comando: sudo -u ucps_caja_s04 cat /srv/ucps-s04/reporte.txt
Salida: Reporte simulado de Tiendas Mass
```

```text
Comando: sudo -u ucps_audit_s04 cat /srv/ucps-s04/reporte.txt
Salida:
cat: /srv/ucps-s04/reporte.txt: Permission denied
```

```text
Comando: sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: echo $?
Salida:
0
```

```text
Comando: sudo -u ucps_audit_s04 test -w /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: echo $?
Salida:
1
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
Caja tiene lectura y escritura a través de ucps_s04. Audit no puede leer, escribir ni atravesar el directorio protegido.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Comprobar que cat muestra el reporte para caja y Permission denied para audit, y que los códigos de salida de test -w son 0 y 1 respectivamente. Ejecutar cada echo $? inmediatamente después del test correspondiente. No se altera el contenido.

## Ejercicio 6: Cambiar a 640, comprobar y restaurar 660

### Antes

Describir estado inicial y predicción.
El reporte tiene modo 660. Caja puede leer y escribir; audit no tiene acceso. Se espera que 640 retire la escritura del grupo sin quitar su lectura.

### Comandos y salida real

```text
Comando: sudo chmod 640 /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: sudo ls -l /srv/ucps-s04/reporte.txt
Salida:
-rw-r----- 1 root ucps_s04 33 Dec 22 23:05 /srv/ucps-s04/reporte.txt
```

```text
Comando: sudo -u ucps_caja_s04 cat /srv/ucps-s04/reporte.txt
Salida: Reporte simulado de Tiendas Mass
```

```text
Comando: sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: echo $?
Salida:
1
```

```text
Comando: sudo chmod 660 /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: sudo ls -l /srv/ucps-s04/reporte.txt
Salida:
-rw-rw---- 1 root ucps_s04 33 Dec 22 23:05 /srv/ucps-s04/reporte.txt
```

```text
Comando: sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
Salida: (Sin salida)
```

```text
Comando: echo $?
Salida:
0
```

```text
Comando: sudo -u ucps_audit_s04 cat /srv/ucps-s04/reporte.txt
Salida:
cat: /srv/ucps-s04/reporte.txt: Permission denied
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
Con modo 640, caja conserva lectura pero pierde escritura. Al regresar a 660, recupera escritura. Audit sigue sin acceso porque no pertenece al grupo ucps_s04 y tampoco puede atravesar el directorio 770.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Comparar los códigos 1 y 0 de test -w antes y después de la recuperación. Confirmar que el archivo vuelve a -rw-rw----.

## Cierre

Qué aprendí: A crear usuarios y grupos, asignar permisos a un grupo autorizado, probar el acceso con sudo -u y recuperar los permisos sin modificar datos.

Qué quedó pendiente y por qué: nada

Enlace al commit en GitHub: [Link to .md](https://github.com/MrNightfall54/ucsp-infraestructura-ti/edit/main/s04/bitacora-s04-s08-A01.md)

Hash del commit: 8ec47cc
