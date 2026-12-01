# Manual de usuario de CalifiApp

Para el docente que usa CalifiApp. No necesitas saber programar.

## 1. Abrir CalifiApp

1. Entra a la carpeta de califiapp en el explorador de archivos
2. En la barra de direcciones, borra lo que aparece y abre la terminal escribiendo "powershell"
3. Ya en la terminal escribe el comando "python src/main.py" para iniciar laaplicación

> ¿Solo quieres conocer el programa? Usa `python src/main.py --ejemplo`: carga 8 alumnos de práctica y no guarda nada.

## 2. Las opciones, una por una

| Opción | Qué hace | Cómo se usa |
|--------|----------|-------------|
| 1. Registrar alumnos | Da de alta a tus alumnos (máximo 30, sin repetir nombres). | Escribe un nombre y Enter. Para terminar, deja el nombre vacío. |
| 2. Capturar calificaciones | Pide los 3 parciales solo de los que aún no tienen. | Escribe cada calificación de 0 a 10 (puedes usar 8.5). |
| 3. Calcular promedio y estatus | Calcula el promedio de cada alumno y muestra s cada alumno | Elegir la opción 3, toma las cañificaciones regsitradas anterioirmente |
| 4. Mostrar reporte del grupo | Muetsra inofrmación organizada sobre el grupo, incluyendo nombre de cada alumno, pormedios y esatus, inluyendo tambien el promedio general del grupo y el número de alumnos registardos | Seleccionar la opcion 4, tomará la información antes registarda |
| 5. Ver lista del grupo | Te muestra una lista con los alumnos resgitrados | Elegir ocpión 5, tomará los alumnos regsitrados |
| 6. Consultar a un alumno | Seleciona un alumno para mostrar sus calificaciones de cada parcial, su promedio general y el estatus | Selleciona la ocpion 6, ingresa el nombre algún alumno registrado |
| 7. Ver alumnos en riesgo | Muestra a los alumnos con un promedio menor 6 ordenados de menor a mayor | Elegir la opcion 7 del menú |
| 8. Exportar reporte a Excel | Crea un reporte en Excel con todos los alumnos y sus promedios ordenados de menor al mayor | Elegir la opcion 8, abrir la carpeta data y dar doble clic en reporte_grupo.csv |
| 9. Estadísticas del grupo | Nos muestra cuantos de los alumnos aprobaron y a los que reprobaron, el porcentaje de aprobación, el promedio grupal y los promedios más altos y más bajos  | Elegir la opcion 9 del menú |
| 10. Corregir una calificación | Nos deja modificar la calificacion de un parcial de un alumno sin tener que borrar o capturar a todo el grupo | Elegir la opción 10, escribimos el nombre del alumno, seleccionamos el parcial y modificamos la calificacion del 0 al 10 |
| 0. Salir | Finaliza el programa | Elegir ocpión 0 |

## 3. ¿Dónde quedan mis datos?

- En el archivo .json creado automáticamnete, guardado en la carpte data de CalifiApp

## 4. Si algo sale mal

| Mensaje | Qué hacer |
|---------|-----------|
| Opción no válida. Escribe un número del 0 al 10.| Solo puedes sellecionar las ocpiones que vienen en califiapp |
|  No encontré a <alumno consultado> en el grupo. Revisa la lista (opción 5). | Revisa que se haya ingresado bien el nombre o le falta algún acento |
| ¡Cuidado! <nombre del archivo> está dañado. CalifiApp inicia vacía. | El archivo .json fue remplazado, revisa que no haya nigún error en el archivo y vuelve a ejecutar el programa |
| No se pudo exportar: cierra reporte_grupo.csv en Excel y vuelve a intentar. | El sistema detecta que ya tienees un archivo de reporte abierto, cierralo y vuelve a exportar el reporte |