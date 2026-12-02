# Bitácora semana 02 sesión 03

## Identificación
- Código de estudiante: Fernando Huamani
- Entorno utilizado: Terminal de Linux.
- Estado: Ejecutado
- Ruta real de trabajo: `/home/mrdino/ucps-s02`

## Comandos y resultados

El guion (-) indica que no se observa una salida de texto en la terminal. En nano y less, la pantalla interactiva no quedó registrada en la captura.

### Comando 1

```text
Comando: mkdir ucps-s02
Salida: -
```

### Comando 2

```text
Comando: cd ucps-s02
Salida: -
```

### Comando 3

```text
Comando: mkdir docs archivo registros reportes
Salida:-
```

### Comando 4

```text
Comando: pwd
Salida:
/home/mrdino/ucps-s02
```

### Comando 5

```text
Comando: ls
Salida:
archivo  docs  registros  reportes
```

### Comando 6

```text
Comando: nano docs/inventario.txt
Salida:
-
```

### Comando 7

```text
Comando: nano registros/servicios.log
Salida:-
```

### Comando 8

```text
Comando: ls docs
Salida:
inventario.txt
```

### Comando 9

```text
Comando: ls registros/
Salida:
servicios.log
```

### Comando 10

```text
Comando: cat docs/inventario.txt
Salida:
servidor archivos e inventario
router comunicacion
cajas venta y consulta
```

### Comando 11

```text
Comando: less registros/servicios.log
Salida:-
```

### Comando 12

```text
Comando: cd docs/
Salida:-
```

### Comando 13

```text
Comando: pwd
Salida:
/home/mrdino/ucps-s02/docs
```

### Comando 14

```text
Comando: cd ..
Salida:-
```

### Comando 15

```text
Comando: pwd
Salida:
/home/mrdino/ucps-s02
```

### Comando 16

```text
Comando: cp -i docs/inventario.txt docs/revision.txt
Salida:-
```

### Comando 17

```text
Comando: ls docs
Salida:
inventario.txt  revision.txt
```

### Comando 18

```text
Comando: mv -i docs/revision.txt docs/informe.txt
Salida:-
```

### Comando 19

```text
Comando: ls docs
Salida:
informe.txt  inventario.txt
```

### Comando 20

```text
Comando: mv -i docs/informe.txt archivo/informe.txt
Salida:-
```

### Comando 21

```text
Comando: ls docs
Salida:
inventario.txt
```

### Comando 22

```text
Comando: ls archivo/
Salida:
informe.txt
```

### Comando 23

```text
Comando: cp -i archivo/informe.txt docs/borrador.txt
Salida:-
```

### Comando 24

```text
Comando: ls docs
Salida:
borrador.txt  inventario.txt
```

### Comando 25

```text
Comando: pwd
Salida:
/home/mrdino/ucps-s02
```

### Comando 26

```text
Comando: rm -i docs/borrador.txt
Salida:
rm: remove regular file 'docs/borrador.txt'? y
```

### Comando 27

```text
Comando: ls docs
Salida:
inventario.txt
```

### Comando 28

```text
Comando: ls archivo
Salida:
informe.txt
```

### Comando 29

```text
Comando: cp -i docs/inventario.txt docs/nota.txt
Salida: -
```

### Comando 30

```text
Comando: mv -i docs/nota.txt docs/nota-revisada.txt
Salida: -
```

### Comando 31

```text
Comando: mv -i docs/nota-revisada.txt archivo/
Salida:-
```

### Comando 32

```text
Comando: ls docs
Salida:
inventario.txt
```

### Comando 33

```text
Comando: ls archivo
Salida:
informe.txt  nota-revisada.txt
```

## Reto y explicación
- Mi propuesta antes de ejecutar: Copiar `docs/inventario.txt` a `docs/nota.txt`, renombrar la copia a `docs/nota-revisada.txt` y moverla a `archivo/`, los tres comandos se registran arriba
- Resultado observado: En `docs` quedó `inventario.txt` y en `archivo` quedaron `informe.txt` y `nota-revisada.txt`.
- Explicación: use `cp -i` para conservar el archivo original y `mv -i` para renombrar y trasladar la copia. Verifiqué ambos directorios con `ls`.

## Cierre
- Qué aprendí: A crear directorios y archivos, navegar entre rutas, consultar contenido, copiar, renombrar, mover y eliminar archivos de manera controlada.
- Duda o error y cómo lo revisé: ninguno
- Qué quedó pendiente: revisar en github

## Preguntas de la sesión
- Diferencia entre copiar y mover: `cp` crea una copia y conserva el archivo original, `mv` cambia el nombre o la ubicación del archivo sin dejar una copia en el origen.
- Cómo salir de less: con la tecla `q`.
- Precaución que tomé con rm: Comprobé mi ubicación con `pwd`, utilicé `rm -i docs/borrador.txt`, revisé el nombre solicitado y confirmé con `y`, después verifiqué que el borrador desapareció y que el inventario y el informe permanecieron.
