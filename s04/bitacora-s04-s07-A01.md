# Bitácora Semana 04 - Sesión 07

Código: sesion 7
Entorno: Ubuntu WSL2
Estado: ejecutado
Caso simulado de Tiendas Mass, Perú.

## Ejercicio 1: Preparar e inspeccionar archivos con modo 600

### Antes

Describir estado inicial y predicción.
La cuenta normal de Ubuntu es fernandohm. Se espera que la carpeta s04 aún no exista y que ambos archivos queden accesibles solo para su propietario.

### Comandos y salida real

```text
Comando: id -un
Salida: fernandohm
```

```text
Comando: mkdir s04
Salida: (Sin salida)
```

```text
Comando: cd s04
Salida: (Sin salida)
```

```text
Comando: pwd
Salida: /home/fernandohm/ucsp-infraestructura-ti/s04
```

```text
Comando: printf "Reporte simulado de Tiendas Mass\n" > reporte.txt
Salida: (Sin salida)
```

```text
Comando: cp -i reporte.txt traspaso.txt
Salida: (Sin salida)
```

```text
Comando: chmod 600 reporte.txt traspaso.txt
Salida: (Sin salida)
```

```text
Comando: ls -l
Salida:
total 8
-rw------- 1 fernandohm fernandohm 33 Dec 22 21:27 reporte.txt
-rw------- 1 fernandohm fernandohm 33 Dec 22 21:28 traspaso.txt
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
Se espera tener reporte.txt y traspaso.txt con modo 600 (rw-------). Únicamente el propietario puede leer y escribir; el grupo y otros no tienen acceso.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Resultado esperado: ambos archivos con -rw-------. Comparar con ls -l. Si mkdir indica que la carpeta ya existe, detenerse y usar un nombre nuevo sin sobrescribir archivos. No se requiere restauración.

## Ejercicio 2: Agregar y retirar lectura del grupo

### Antes

Describir estado inicial y predicción.
reporte.txt tiene modo 600. Se espera que g+r permita lectura al grupo y g-r retire ese permiso.

### Comandos y salida real

```text
Comando: chmod g+r reporte.txt
Salida:(Sin salida)
```

```text
Comando: ls -l reporte.txt
Salida:
-rw-r----- 1 fernandohm fernandohm 33 Dec 22 21:27 reporte.txt
```

```text
Comando: chmod g-r reporte.txt
Salida: (Sin salida)
```

```text
Comando: ls -l reporte.txt
Salida:
-rw------- 1 fernandohm fernandohm 33 Dec 22 21:27 reporte.txt
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
El modo pasa de 600 a 640 y regresa a 600. El propietario conserva lectura y escritura; solamente cambia el permiso de lectura del grupo.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Comprobar que aparezca -rw-r----- al agregar lectura y -rw------- al retirarla. El estado inicial queda restaurado y el contenido no cambia.

## Ejercicio 3: Aplicar 640 y explicar 600, 640 y 644

### Antes

Describir estado inicial y predicción.
El archivo tiene modo 600. Se predice que 640 dará lectura al grupo y que 644 permitirá lectura tanto al grupo como a otros.

### Comandos y salida real

```text
Comando: chmod 640 reporte.txt
Salida: (Sin salida)
```

```text
Comando: ls -l reporte.txt
Salida:
-rw-r----- 1 fernandohm fernandohm 33 Dec 22 21:27 reporte.txt
```

```text
Comando: chmod 600 reporte.txt
Salida: (Sin salida)
```

```text
Comando: ls -l reporte.txt
Salida:
-rw------- 1 fernandohm fernandohm 33 Dec 22 21:27 reporte.txt
```

```text
Comando: chmod 644 reporte.txt
Salida: (Sin salida)
```

```text
Comando: ls -l reporte.txt
Salida:
-rw-r--r-- 1 fernandohm fernandohm 33 Dec 22 21:27 reporte.txt
```

```text
Comando: chmod 640 reporte.txt
Salida:
(Sin salida)
```

```text
Comando: ls -l reporte.txt
Salida:
-rw-r----- 1 fernandohm fernandohm 33 Dec 22 21:27 reporte.txt
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
El modo 600 permite lectura y escritura al propietario; 640 añade lectura para el grupo; 644 añade lectura también para otros. El propietario conserva rw en los tres modos.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Comparar las tres salidas con la predicción. Restaurar el modo 640 al finalizar, sin usar 777. El archivo debe quedar con -rw-r-----.

## Ejercicio 4: Cambiar propietario y recuperar traspaso.txt

### Antes

Describir estado inicial y predicción.
traspaso.txt pertenece a mrdino:mrdino y tiene modo 600. Se espera que la lectura sin sudo falle cuando el propietario sea root.

### Comandos y salida real

```text
Comando: ls -l traspaso.txt
Salida:
-rw------- 1 fernandohm fernandohm 33 Dec 22 21:28 traspaso.txt
```

```text
Comando: sudo chown root:root traspaso.txt
Salida: (Sin salida)
```

```text
Comando: ls -l traspaso.txt
Salida:
-rw------- 1 root root 33 Dec 22 21:28 traspaso.txt
```

```text
Comando: cat traspaso.txt
Salida:
cat: traspaso.txt: Permission denied
```

```text
Comando: sudo chown "$(id -un):$(id -gn)" traspaso.txt
Salida: (Sin salida)
```

```text
Comando: ls -l traspaso.txt
Salida:
-rw------- 1 fernandohm fernandohm 33 Dec 22 21:28 traspaso.txt
```

```text
Comando: cat traspaso.txt
Salida: Reporte simulado de Tiendas Mass
```

### Después

Explicar el cambio observado y a qué usuario/grupo afecta.
Al cambiar el propietario a root:root, mrdino pierde el acceso al contenido porque el modo 600 lo reserva al propietario. Al devolver el propietario y grupo originales, recupera la lectura.

### Comprobación y recuperación

¿Qué resultado esperaba? ¿Qué obtuve? ¿Qué restauré?
Se espera Permission denied al ejecutar cat sin sudo y el contenido original al repetirlo luego de restaurar mrdino:mrdino. El modo final debe seguir siendo 600.

## Cierre

Qué aprendí: A interpretar permisos Linux, utilizar chmod simbólico y numérico, cambiar propietarios con chown y recuperar el acceso a un archivo de prueba.

Qué quedó pendiente y por qué: nada
Enlace al commit en GitHub: [Link to .md](https://github.com/MrNightfall54/ucsp-infraestructura-ti/edit/main/s04/bitacora-s04-s07-A01.md)
Hash del commit: f786855
