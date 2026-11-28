# CalifiApp

Registrar y consultar las calificaciones de un grupo desde la consola.

Proyecto Scrum del **Submódulo 2: Aplica metodologías ágiles para el desarrollo de software**
CBTIS No. 200 · Programación · 3AM PRG · Docente: Mtro. Omar Torres Sánchez

## Equipo Scrum

| Rol | Integrante |
|-----|------------|
| Product Owner | Miguel Ángel Macias Hernández |
| Scrum Master | Blas Israel Bautista Sánchez |
| Equipo de desarrollo | Blas Israel Bautista Sánchez |

Tablero del proyecto: (https://github.com/users/miguelon-67-69/projects/1)

## Historias de usuario terminadas

| HU | Historia | Estado |
|----|----------|--------|
| HU-01 | Registrar alumnos (máximo 30, sin nombres repetidos) | Terminada |
| HU-02 | Capturar calificaciones de 0 a 10 | Terminada (Sprint 2: solo pide a los que faltan) ||
| HU-03 | Calcular promedio y estatus (aprueba con 6) | Terminada |
| HU-04 | Mostrar reporte del grupo | Terminada |
| HU-05 | Ver la lista del grupo en orden alfabético con su total | Terminada (Sprint 1) |
| HU-06 | Consultar a un alumno: sus parciales y su promedio | Terminada (Sprint 1) |
| HU-07 | Guardar el grupo en data/califiapp.json y cargarlo al abrir | Terminada (Sprint 2) |
| HU-08 | Ver alumnos en riesgo (promedio menor a 6), del más bajo al más alto | Terminada (Sprint 2) |


## Requisitos

- Windows 10 u 11 con **Python 3.10 o más reciente** (comprueba con `python --version`).
- No necesita internet ni librerías externas: solo usa la biblioteca estándar de Python (`json`, `csv`, `os`, `sys`, `unittest`).
- Excel (o cualquier hoja de cálculo) para abrir el reporte exportado.

## Instalación paso a paso (en una computadora nueva)

1. Copia la carpeta **califiapp** a **Documentos** (o extrae el ZIP ahí).
2. Abre PowerShell **dentro de la carpeta califiapp**.
3. Crea el entorno virtual (solo la primera vez):

```
python -m venv .venv
```

4. Actívalo. Si PowerShell dice que "la ejecución de scripts está deshabilitada", escribe primero la segunda línea:

```
.venv\Scripts\Activate.ps1
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Al activarlo, la línea empieza con **(.venv)**.

5. Instala los requisitos (no descarga nada, pero deja el ritual listo para el futuro):

```
pip install -r requirements.txt
```
## Cómo ejecutar

```
python src/main.py
```

Modo de práctica, con 8 alumnos de ejemplo y **sin guardar nada** (tus datos reales no se tocan):

```
python src/main.py --ejemplo
```

Si `python` no se reconoce, usa `py` en lugar de `python`.

## Sprint 1 (9 y 10 de noviembre de 2026)

**Objetivo del Sprint:** (copia aquí el objetivo de tu equipo)

Incremento: opciones 5 (HU-05) y 6 (HU-06) del menú, con 5 pruebas nuevas (18 en total).

Lo que aprendimos en la Sprint Review: (lo llenas en la Jugada 9)

## Sprint 2 (17 y 20 de noviembre de 2026)

**Objetivo del Sprint:** que CalifiApp recuerde al grupo al cerrarla y le avise al docente qué 
alumnos van reprobando.

Incremento: módulo `almacen.py` (HU-07), opción 7 (HU-
08) y corrección del defecto de captura. 26 pruebas. Velocidad: 7 puntos.

Lo que aprendimos en el Sprint 2: al guardar los datos apareció un defecto que antes no se nota
ba (la opción 2 volvía a pedir las calificaciones de todos y las sobrescribía). Lo corregimos d
entro del sprint porque ponía en riesgo el objetivo.

Abre PowerShell **dentro de la carpeta califiapp** y escribe:

```
python src/main.py
```

Si `python` no se reconoce, usa `py src/main.py`.

## Cómo correr las pruebas

```
python -m unittest discover -s tests -v
```

Debe decir **Ran 18 tests** y **OK**.

## Estructura del proyecto

```
califiapp/
├── README.md          <- la "portada" del proyecto
├── .gitignore         <- lo que Git NO debe guardar
├── data/
├── src/
│   ├── main.py            (menú de consola)
│   └── calificaciones.py  (lógica de las HU)
└── tests/
    └── test_calificaciones.py  (13 pruebas)
```

# Definición de Terminado (DoD)

Una tarjeta pasa a **Terminado** solo si cumple las 4:

 - [ ] Cumple los criterios de aceptación de su historia.
 - [ ] Las pruebas pasan: `python -m unittest discover -s tests` dice **OK**.
 - [ ] Un compañero del equipo revisó el cambio antes del commit.
 - [ ] El README quedó actualizado.

## Reglas del equipo para usar Git

- Antes de cada commit corre las pruebas: deben decir **OK**.
- Un commit = un cambio con sentido. El mensaje dice **qué hiciste**:
  - Bien: `HU-02: valida calificaciones de 0 a 10`
  - Mal: `cambios`, `ya quedó`, `asdf`
- Revisa con `git status` en qué estado estás (es tu GPS).
- Si algo se rompe y no has hecho commit: `git restore .`
- Nunca borres ni modifiques la carpeta oculta `.git`.
- Haz `git push` **antes de apagar** o reiniciar la computadora.
- Antes de empezar a trabajar en equipo, trae lo nuevo con `git pull`.
- Cada historia se trabaja en su **propia rama** (ejemplo: `hu01-nombre-repetido`) y entra a `main` por Pull Request.
- Cierra tu sesión de GitHub al terminar: la PC del laboratorio es compartida.

Respaldo en la nube: este repositorio en GitHub (público, para que el docente lo revise).

## El ritual de cada clase

1. Instala Git: `git --version`
2. Dile quién eres: `git config --global user.name "Tu Nombre"` y `git config --global user.email "tu@correo.com"`
3. Baja tu proyecto: `git clone URL` y `cd califiapp`
4. Trabaja y prueba: `python src/main.py`
5. Toma la foto: `git add .` y `git commit -m "mensaje"`
6. Súbelo **antes de apagar**: `git push`

> La computadora olvida todo. GitHub no.
