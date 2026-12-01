# cierre-notas-tupad

Skill de Claude Code que calcula la **nota final de cierre de cursada** de **Programación I a IV (TUPaD)**. Toma las notas del calificador de Moodle (tup.sied), aplica las reglas de cierre y arma dos cosas:

- la **planilla de importación de Quinttos**, completa y con el desplegable intacto, lista para subir;
- un **detalle por alumno** que se puede auditar: de qué instancia salió cada nota, qué condición le corresponde y por qué.

Esta es la versión de la **profesora o coordinación**, que cierra la materia entera. Para que cada tutor vea solo su comisión, está la versión gemela: **[cierre-notas-tutor](https://github.com/CinRigoniG/cierre-notas-tutor)**. Las dos usan exactamente las mismas reglas y el mismo código.

---

## Índice
1. [Qué necesitás](#1-qué-necesitás)
2. [Instalación](#2-instalación)
3. [Cómo se usa](#3-cómo-se-usa)
4. [Qué te va a preguntar](#4-qué-te-va-a-preguntar)
5. [Qué archivos genera](#5-qué-archivos-genera)
6. [Las reglas, en corto](#6-las-reglas-en-corto)
7. [Instancias orales: el archivo de ajustes](#7-instancias-orales-el-archivo-de-ajustes)
8. [Antes de importar a Quinttos](#8-antes-de-importar-a-quinttos)
9. [Problemas frecuentes](#9-problemas-frecuentes)
10. [Actualizar y mantener](#10-actualizar-y-mantener)
11. [Uso manual (sin Claude)](#11-uso-manual-sin-claude)

---

## 1. Qué necesitás

| Requisito | Para qué |
|---|---|
| **Claude Code** | Es quien usa la skill. |
| **La skill [tup-campus-navigator](https://github.com/Group-Active-IA/Skill-Moodle)**, instalada con su `install.sh` y con tu usuario del campus | Esta skill se conecta a Moodle con el cliente, el entorno de Python y las credenciales de tup-campus-navigator (`~/.moodle-skill/.env`). No guarda ninguna credencial propia. |
| **Python con openpyxl** | Para leer y escribir las planillas: `pip install openpyxl` |
| **Git** (en Windows, con **Git Bash**) | Para instalar y actualizar la skill. |
| **Rol de profesora o coordinación en el curso** | Para leer el calificador de **todas** las comisiones. Con el rol de tutor, Moodle no deja ver las comisiones ajenas. En ese caso, usá la versión para tutores. |

## 2. Instalación

Abrí **Git Bash** y ejecutá:

```bash
git clone https://github.com/CinRigoniG/cierre-notas-tupad ~/.claude/skills/cierre-notas-tupad
pip install openpyxl
```

Después **cerrá y volvé a abrir Claude Code**. Para comprobar que quedó instalada, preguntale a Claude «¿qué skills tenés?»: tiene que aparecer `cierre-notas-tupad`.

## 3. Cómo se usa

Abrí Claude Code en una carpeta de trabajo, por ejemplo `Cierre_A2026`, y pedile el cierre en tus palabras:

> Cerrá Programación 1. El acta de Quinttos está en `D:\Descargas\importacion_calificaciones_C1_-_A26_Programacion_I_2026.xlsx`

> Calculá las notas finales de Prog 4.

> ¿Quién promociona en Prog 2?

Claude sigue siempre estos pasos:

1. **Pregunta si hubo una instancia oral** en algún examen (ver la [sección 7](#7-instancias-orales-el-archivo-de-ajustes)).
2. **Baja el calificador del aula en ese momento.** Nunca usa un export viejo, porque dejaría afuera las notas cargadas después.
3. **Te muestra cómo clasificó cada actividad del aula:** si es P1, P2 o TPI, si es una extraordinaria o si queda excluida. Si algo está mal clasificado, decíselo y lo corrige antes de calcular.
4. **Calcula** y te muestra el resumen: cuántos promocionan, quedan regulares, recursan, quedan pendientes o no tienen notas.
5. **Te marca lo que hay que revisar a mano:** cruces de nombres dudosos, alumnos que están en el acta y no en el aula (o al revés), y los pendientes.

Los cursos de la cohorte A2026 en tup.sied son **Prog I = 74, Prog II = 81, Prog III = 82 y Prog IV = 57**.

## 4. Qué te va a preguntar

| Pregunta | Por qué |
|---|---|
| **¿Hubo instancia oral en algún examen?** | El oral no está en Moodle. Si lo hubo, te pide la planilla o el link de cada tutor (ver la [sección 7](#7-instancias-orales-el-archivo-de-ajustes)). |
| **¿Cuáles son las condiciones para aprobar el oral?** | No están fijas en la skill: pueden cambiar de un examen a otro, por ejemplo «las dos preguntas conceptuales bien». |
| **¿Dónde está el acta de Quinttos?** | Tiene que ser el archivo **tal como lo descargás de Quinttos**. Sin acta, igual arma el detalle con la lista de alumnos del aula, pero no genera la planilla de importación. |
| **Cruces de nombres dudosos** | Moodle no muestra el DNI, así que el acta se cruza con el aula por nombre. Cuando el cruce no es exacto, por ejemplo «PEREZ JUAN» en el acta y «PEREZ JUAN CARLOS» en Moodle, te pide que lo confirmes. |

## 5. Qué archivos genera

Todo queda en `<carpeta>/Calculado/`:

### `importacion_calificaciones_..._CALCULADO.xlsx`
Una copia del acta de Quinttos con la columna **«Calificacion Final»** completa. Se puede importar directo.
- Conserva el **desplegable**, las fotos y el formato original. Solo cambia esa columna.
- Las notas van como texto de la lista del desplegable (`10` … `1`), igual que si las eligieras a mano.
- **No pisa el acta original.**

### `Detalle_cierre_<materia>.xlsx`
| Hoja | Qué tiene |
|---|---|
| **Cierre** | Una fila por alumno con: matrícula, DNI, nombre en el acta y en Moodle, cómo se cruzaron, comisión, **P1, P2 y TPI con la instancia de donde salió cada nota**, si rindió extraordinaria, el ajuste confirmado (si hubo), la **condición**, la nota de 0 a 100, la **calificación de Quinttos** y el **motivo**. Los colores marcan la condición: verde promociona, amarillo regular, rojo recursa y violeta pendiente. |
| **Resumen** | Cuántos alumnos hay en cada condición y en cada nota, la fecha en que se bajó el calificador y las condiciones del oral que se usaron. |
| **En Moodle, no en el acta** | Alumnos del aula que no se pudieron cruzar con el acta. |
| **Instancias** | Cada actividad del aula y cómo se clasificó. |

## 6. Las reglas, en corto

El detalle completo, con ejemplos, está en **[`reglas.md`](reglas.md)**, que es la única fuente de las reglas. Este es el resumen:

**De dónde sale cada nota**
- **P1, P2 y TPI**: la **mejor** nota entre todas las instancias (parcial, recuperatorio y extraordinaria). Sin nota en ninguna, vale 0.
- **Extraordinarias de parciales**: valen como máximo **50**. Quien rinde una extraordinaria queda **regular siempre**.
- **Prog III y IV, P2 con desarrollo, cuestionario y oral**:

  | Desarrollo | Cuestionario | Oral | Nota del parcial |
  |---|---|---|---|
  | menos de 60 | — | — | la del desarrollo |
  | 60 o más | menos de 60 | — | la del cuestionario |
  | 60 o más | 60 o más | aprobado | **la del cuestionario** |
  | 60 o más | 60 o más | desaprobado | regular (50) |
  | 60 o más | 60 o más | sin confirmar | **Pendiente** |

**Condición final** (se evalúa en este orden)

| Condición | Cuándo | Nota | Quinttos |
|---|---|---|---|
| **Recursa** | algún parcial con menos de 40, o ausente | mín(NF; 20) | 1 o 2 |
| **Promociona** | P1, P2 y TPI con 60 o más, sin extraordinaria y sin oral desaprobado | NF | 6 a 10 |
| **Regular** | todo lo demás: un parcial entre 40 y 59, extraordinaria, oral desaprobado, sin TPI o TPI con menos de 60 | 50 | 5 |
| **Pendiente** | promocionaría, pero falta confirmar el oral | — | (vacío) |
| **Sin notas** | no está en el aula, o tiene todo en 0 | — | (vacío) |

`NF = ((P1 + P2) / 2) × 0,3 + TPI × 0,7`. La calificación de Quinttos es `redondeo(nota / 10)`, con la mitad hacia arriba y mínimo 1. Nunca se usa `Au.`.

## 7. Instancias orales: el archivo de ajustes

El resultado de un oral **no está en Moodle**, y la skill **nunca lo deduce**. Cuando hubo oral, Claude:

1. pide **la planilla o el link de cada tutor** (un .xlsx o .csv, o un Google Sheets). Si el link es privado, hay que descargarlo como .xlsx o compartirlo como «cualquier persona con el link»;
2. pregunta las **condiciones de aprobación** del oral;
3. muestra, alumno por alumno, la nota del aula al lado del resultado del oral, y marca lo que no cierra;
4. pide que **confirmes** cada resultado;
5. guarda lo confirmado en un archivo de **ajustes**, que queda como registro.

### Formato del archivo de ajustes (`ajustes_<materia>.csv`)
Un ajuste por línea, separado por `;`. El alumno se identifica con el email o con «APELLIDO NOMBRE» tal como figura en Moodle. Las líneas que empiezan con `#` son notas, y se copian a la hoja Resumen.

```text
# Oral P2: aprobado = las dos preguntas conceptuales bien (confirmado por la profesora)
alumno;examen;nota;motivo
alumno1@mail.com;ORAL-P2;APROBADO;oral 27/11, planilla C4-05
alumno2@mail.com;ORAL-P2;DESAPROBADO;oral 27/11, planilla C4-05
PEREZ JUAN;P2;75;nota confirmada por el tutor
GOMEZ ANA;REGULAR;;no puede promocionar (definido por la profesora)
```

| examen | nota | Efecto |
|---|---|---|
| `ORAL-P1` / `ORAL-P2` | `APROBADO` | Con el desarrollo aprobado, el parcial vale el cuestionario. |
| `ORAL-P1` / `ORAL-P2` | `DESAPROBADO` | Queda regular (50). |
| `P1` / `P2` / `TPI` | 0 a 100 | Esa nota reemplaza la del aula para ese examen. |
| `REGULAR` | (vacío) | No puede promocionar: queda con 50, salvo que recurse. |

El archivo se puede guardar desde Excel, el Bloc de notas o cualquier editor: la skill lee UTF-8, UTF-16 y ANSI. Si una línea tiene un error, por ejemplo un alumno que no está en el aula o un resultado que no es APROBADO ni DESAPROBADO, **no calcula nada** y te dice qué línea revisar.

Si no hay planilla del oral, los alumnos que dependían de él para promocionar quedan **Pendientes**, con la línea vacía en el acta, hasta que llegue la confirmación.

## 8. Antes de importar a Quinttos

- [ ] Revisé los cruces marcados **«parcial (revisar)»** en la columna «Cruce» (naranja).
- [ ] Crucé los que figuran como «no está en Moodle» con la hoja «En Moodle, no en el acta»: a veces es la misma persona con otro nombre.
- [ ] No quedan **Pendientes**, o sé por qué quedan.
- [ ] Si tenía una planilla anterior, entiendo cada diferencia. La causa típica es un TPI corregido después del export anterior.
- [ ] El calificador se bajó **hoy**: la fecha está en la hoja Resumen.

La skill **no carga nada en Quinttos ni en Moodle**: la importación la hacés vos.

## 9. Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| «el acta no tiene el desplegable de Quinttos» | El archivo pasó por otra herramienta que borró la validación de datos. Volvé a descargar el acta de Quinttos y no la abras ni la guardes con otra herramienta antes de pasarla. |
| «no pude leer el calificador de …: nopermissiontoviewgrades» | Tu rol no puede ver esa comisión. La versión de la profesora necesita rol de profesora o coordinación. Si sos tutor, usá **cierre-notas-tutor**. |
| ReadTimeout o el aula tarda mucho | El calificador de algunas comisiones es pesado. Volvé a intentar en un rato. |
| Error de codificación (UTF-8) | Actualizá la skill (ver la [sección 10](#10-actualizar-y-mantener)): las versiones nuevas leen los archivos de Excel y del Bloc de notas en cualquier codificación. |
| Una actividad está mal clasificada (por ejemplo, un simulacro contado como parcial) | Decíselo a Claude y la corrige. A mano, se corrige con `--instancias override.json` (ver la [sección 11](#11-uso-manual-sin-claude)). |
| Una extraordinaria aparece con 0 notas y la fecha ya pasó | Falta corregirla o cargarla en el aula. Las notas de esos alumnos todavía no están. |
| Muchos alumnos «Pendiente» en Prog III o IV | Falta la planilla del oral (ver la [sección 7](#7-instancias-orales-el-archivo-de-ajustes)). |

## 10. Actualizar y mantener

Para tener la última versión de las reglas y del código:

```bash
git -C ~/.claude/skills/cierre-notas-tupad pull
```

- La versión de las reglas figura en el encabezado de [`reglas.md`](reglas.md), así que pueden comparar si todos tienen la misma.
- **No cambies las reglas en tu copia.** Si algo no cierra, avisá: las reglas las define la profesora y tienen que ser iguales para todo el equipo.
- Quien mantiene la skill: si cambia una regla, se cambian `reglas.md` y `scripts/calcular_cierre.py` en el mismo paso, se copian los dos a **cierre-notas-tutor** (`reglas.md` y `scripts/*.py` tienen que quedar idénticos) y se suben los dos repos.

## 11. Uso manual (sin Claude)

Los scripts se pueden correr directo desde Git Bash. Para bajar los datos se usa el Python del entorno de tup-campus-navigator, porque tiene httpx. Para calcular se usa el Python del sistema, porque tiene openpyxl.

```bash
S=~/.claude/skills/cierre-notas-tupad/scripts
VENV=~/.claude/skills/tup-campus-navigator/.venv/Scripts/python.exe

# 1. Bajar el calificador del curso (74 = Prog I)
$VENV $S/bajar_calificador.py 74 _datos/calificador_74.json

# 2. Ver cómo se clasifica cada actividad
python $S/calcular_cierre.py _datos/calificador_74.json acta.xlsx Calculado Prog1 --solo-instancias

# 3. Calcular
python $S/calcular_cierre.py _datos/calificador_74.json acta.xlsx Calculado Prog1 [--ajustes ajustes.csv]
```

| Opción | Para qué |
|---|---|
| `-` en lugar del acta | Arma el detalle con la lista de alumnos del aula, sin planilla de importación. |
| `--ajustes archivo.csv` | Orales y notas confirmadas (ver la [sección 7](#7-instancias-orales-el-archivo-de-ajustes)). |
| `--comision C1-05[,C1-06]` | Calcula solo esas comisiones. Con acta, completa solo sus filas. |
| `--instancias override.json` | Corrige la clasificación por cmid: `{"23513": "P1", "23513_ext": true, "21534": "excluir"}`. |
| `--solo-instancias` | Muestra la clasificación y sale. |
| `--forzar-regular lista.txt` | Una lista de alumnos que no pueden promocionar (equivale a `REGULAR` en los ajustes). |

En `bajar_calificador.py`, `--comision C1-05` o `--mis-comisiones` bajan solo esas comisiones.
