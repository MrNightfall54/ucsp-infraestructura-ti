# Clase 02 - Primeros comandos de Linux

## Identificación

- Código de estudiante: Fernando Huamani
- Usuario de GitHub: MrNightfall54
- Entorno utilizado (WSL2 Ubuntu u otro): Ubuntu
- Estado (Ejecutado / Pendiente de ejecución): Ejecutado
- Ruta real de mi carpeta de práctica: `/home/mrdino/ucps-s01-clase02`

## Registro de ejecución

### Ubicación y navegación

```
Comando:
cd ~

Salida real:
Sin salida.
```

```
Comando:
pwd

Salida real:
/home/mrdino
```

```
Comando:
ls

Salida real:
Android               Lab                  QucsWorkspace
AndroidStudioProjects Music                snap
Desktop               nodesource_setup.sh  Templates
Dev                   Pictures             ucps-material-semana1
Documents             Programs             ucps-s01-clase02
Downloads             Public               Videos
```

```
Comando:
cd ucps-s01-clase02/

Salida real:
Sin salida.
```

```
Comando:
pwd

Salida real:
/home/mrdino/ucps-s01-clase02
```

```
Comando:
cd docs/

Salida real:
Sin salida.
```

```
Comando:
pwd

Salida real:
/home/mrdino/ucps-s01-clase02/docs
```

```
Comando:
ls

Salida real:
Sin salida. El directorio estaba vacío.
```

```
Comando:
cd ..

Salida real:
Sin salida.
```

```
Comando:
pwd

Salida real:
/home/mrdino/ucps-s01-clase02
```

```
Comando:
ls

Salida real:
docs  respaldo
```

### Creación de directorios

```
Comando:
mkdir ucps-s01-clase02

Salida real:
Sin salida.
```

```
Comando:
cd ucps-s01-clase02/

Salida real:
Sin salida.
```

```
Comando:
mkdir docs respaldo

Salida real:
Sin salida.
```

```
Comando:
ls

Salida de ls en la carpeta principal:
docs  respaldo
```

### Copia de archivos

```
Comando:
cp -i ~/ucps-material-semana1/caso.txt docs/caso.txt

Salida real:
Sin salida.
```

```
Comando:
ls docs/

Salida de ls docs:
caso.txt
```

```
Comando:
cp -i docs/caso.txt respaldo/caso-copia.txt

Salida real:
Sin salida.
```

```
Comando:
ls respaldo/

Salida de ls respaldo:
caso-copia.txt
```

```
Comando:
ls docs/

Salida de ls docs:
caso.txt
```

## Reto individual

- **Comando que propuse:** `cp -i docs/caso.txt respaldo/segundo-caso.txt`
- **Resultado observado:** Al ejecutar `ls respaldo`, se mostraron los archivos `caso-copia.txt` y `segundo-caso.txt`
- **¿Por qué sigue el original en docs?:** Porque el comando `cp` copia el archivo al directorio de destino sin eliminar ni mover el archivo original

### Evidencia del reto

```
Comando:
cp -i docs/caso.txt respaldo/segundo-caso.txt

Salida real:
Sin salida.
```

```
Comando:
ls respaldo

Salida real:
caso-copia.txt  segundo-caso.txt
```

## Cierre

- **Diferencia entre mkdir y cp:** el comando `mkdir` permite crear directorios, mientras que `cp` permite copiar archivos y directorios

- **Cómo confirmé el archivo y el commit en GitHub:** En el portal de Github

- **Una duda:** como puedo copiar un directorio completo con todos sus archivos y subdirectorios?

- **Si quedó pendiente, error o dificultad concreta:** Ninguna
