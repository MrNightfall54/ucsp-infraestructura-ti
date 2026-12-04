# Bitácora semana 02 sesión 04

## Identificación
- Código de estudiante: Fernando Huamani
- Entorno utilizado: terminal de linux
- Estado: ejecutado
- Ruta real de trabajo: `/home/mrdino/ucps-s02`

## Comandos y resultados
Se registran los comandos y sus salidas reales. El guion (-) indica que no hubo salida de texto.

```text
Comando: cd ucps-s02/
Salida:-
```

```text
Comando: pwd
Salida:
/home/mrdino/ucps-s02
```

```text
Comando: ls
Salida:
archivo  docs  registros  reportes
```

```text
Comando: cat registros/servicios.log
Salida:
08:00 INFO caja01 inicio
08:05 ERROR caja01 sin_conexion
08:06 INFO caja02 inicio
08:10 WARN servidor espacio_bajo
08:12 ERROR caja02 inventario_no_disponible
08:15 INFO servidor respaldo_ok
08:18 error caja01 reintento_fallido
08:20 INFO router enlace_ok
```

```text
Comando: grep "ERROR" registros/servicios.log
Salida:
08:05 ERROR caja01 sin_conexion
08:12 ERROR caja02 inventario_no_disponible
```

```text
Comando: grep -n "ERROR" registros/servicios.log
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
```

```text
Comando: grep -ni "ERROR" registros/servicios.log
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
```

```text
Comando: find registros -type f -name "*.log"
Salida:
registros/servicios.log
```

```text
Comando: ls reportes
Salida:
-
```

```text
Comando: grep -ni "ERROR" registros/servicios.log > reportes/errores.txt
Salida:
-
```

```text
Comando: ls reportes
Salida:
errores.txt
```

```text
Comando: cat reportes/errores.txt
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
```

```text
Comando: printf "Revision de practica completada\n" >> reportes/errores.txt
Salida:
-
```

```text
Comando: cat reportes/errores.txt
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
Revision de practica completada
```

```text
Comando: grep -i "ERROR" registros/servicios.log | grep "caja01"
Salida:
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido
```

```text
Comando: grep -i "ERROR" registros/servicios.log | grep "caja01" > reportes/caja01.txt
Salida:
-
```

```text
Comando: ls reportes
Salida:
caja01.txt  errores.txt
```

```text
Comando: cat reportes/caja01.txt
Salida:
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido
```

```text
Comando: ls -R
Salida:
.:
archivo  docs  registros  reportes

./archivo:
informe.txt  nota-revisada.txt

./docs:
inventario.txt

./registros:
servicios.log

./reportes:
caja01.txt  errores.txt
```

```text
Comando: wc -l registros/servicios.log
Salida:
8 registros/servicios.log
```

## Reto y explicación
- Mi propuesta antes de ejecutar: utilizar `grep -i "ERROR" registros/servicios.log | grep "caja01"` para filtrar los errores de caja01 y luego guardar el resultado mediante `> reportes/caja01.txt`
- Resultado observado: se obtuvieron dos registros correspondientes a caja01 y se guardaron en `reportes/caja01.txt`

```text
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido
```

- Explicación: el primer filtro seleccionó los tres registros de error sin distinguir mayúsculas y minúsculas. La tubería mando esos resultados al segundo filtro que selecciono únicamente los registros de caja01, la redirección guardó las dos coincidencias en el reporte

## Cierre
- Qué aprendí: aprendí a buscar contenido con `grep`, localizar archivos con `find`, combinar filtros mediante tuberías y guardar o agregar información a reportes usando redirecciones.
- Duda o error y cómo lo revisé: ninguna
- Qué quedó pendiente: -

## Preguntas de la sesión
- Diferencia entre grep y find: `grep` busca coincidencias dentro del contenido de los archivos, mientras que `find` localiza archivos y directorios
- Qué hacen >, >> y la tubería |: `>` redirige la salida a un archivo, creándolo o reemplazando su contenido, `>>` agrega la salida al final sin borrar el contenido existente,`|` conecta la salida de un comando con la entrada de otro
- Qué evidencia muestra el caso caja01 y qué no permite concluir:
