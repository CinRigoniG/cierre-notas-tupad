---
name: cierre-notas-tupad
description: >-
  Calcula la nota final de cierre de cursada de Programación I a IV (TUPaD) desde el
  calificador de Moodle (tup.sied) y arma la planilla de importación de Quinttos más un
  detalle auditable por alumno (promociona / regular 50 / recursa / línea vacía). Usala
  cuando pidan "cerrar la materia", "notas finales", "planilla de cierre", "acta",
  "importación a Quinttos", "calculá la condición final", "quién promociona", o cuando
  haya que revisar o cambiar las reglas de cierre.
---

# Cierre de notas TUPaD (Prog I a IV)

Las reglas están en `reglas.md`. Son la única fuente: leelas antes de calcular y no
apliques ningún criterio que no figure ahí. Si la profesora cambia una regla, actualizá
`reglas.md` **y** `scripts/calcular_cierre.py` en el mismo paso, y subí la versión del
encabezado de `reglas.md`.

## Entradas
- **Acta de Quinttos**: `importacion_calificaciones_*.xlsx` **tal como sale de Quinttos**,
  con la hoja «Importacion» (alumnos desde la fila 4, nombre en E y nota en F) y la hoja
  oculta «instanciaNNNN», que tiene la lista del desplegable. Si el archivo pasó por
  openpyxl o por otra herramienta que pierde la validación de datos, el script se corta y
  pide el original.
  La nota se escribe directo en el XML de la hoja, como **texto** igual a una opción del
  desplegable (`"10"`…`"1"`), sin tocar las fotos, los estilos ni el resto del archivo
  (`scripts/quinttos.py`). No uses openpyxl para guardar el acta: borra el desplegable.
- **Curso de Moodle** en tup.sied (cohorte A2026): Prog I = 74, Prog II = 81,
  Prog III = 82 y Prog IV = 57. Para cohortes nuevas, ver `aulas.json` de
  tup-campus-navigator.
- **Prog III y IV**: el P2 tiene desarrollo, cuestionario y **oral**. Con el desarrollo
  aprobado y el oral aprobado, el parcial vale **la nota del cuestionario**. Con el oral
  desaprobado, queda regular. Si el oral no está confirmado, el alumno queda **Pendiente**
  (ver la tabla en `reglas.md`). La tabla de instancias del paso 2 muestra
  `P2: nota = desarrollo + cuestionario + oral`. Si una materia no muestra lo que
  esperás, revisalo antes de calcular.

Carpeta de trabajo: la que indique la usuaria, con el acta adentro. Si no la dice, preguntala.

## Requisitos (para instalarla en otra máquina)
- La skill **tup-campus-navigator** instalada con su `install.sh`. Esta skill usa el
  cliente de Moodle de esa skill, su venv y las credenciales de `~/.moodle-skill/.env`
  de quien la corre. Acá no se guarda ninguna credencial.
- Un `python` con **openpyxl**: `pip install openpyxl`.
- Un rol en el curso que pueda ver el calificador **completo**, como el de
  profesora o coordinación. Con el rol de tutor, `gradereport_user_get_grade_items` puede
  devolver `nopermissiontoviewgrades` para las comisiones ajenas, y el cierre sale
  incompleto. Si pasa, avisá y no calcules con datos parciales.

## Paso 0: ¿hubo instancia oral? (no se saltea)
Antes de calcular, preguntá: **«¿En algún examen de esta materia hubo instancia oral?»**
Por ejemplo, el P2 de Prog IV. El resultado del oral no está en el aula.

Si la respuesta es sí:
1. Pedí **la planilla o el link de cada tutor** donde quedó registrado el oral, comisión
   por comisión. Puede ser un .xlsx o .csv que suba, o un link de Google Sheets. Si el
   link no se puede leer (está privado), pedí que lo descarguen como .xlsx o que lo
   compartan como «cualquier persona con el link».
2. **Verificá la instancia.** Para cada alumno con oral, mostrá en una tabla la nota del
   aula de ese examen y lo que dice la planilla del oral. Marcá lo que no cierra: alumnos
   de la planilla que no están en el aula, alumnos que rindieron en el aula pero no
   figuran en la planilla, o resultados ambiguos.
3. **Preguntá las condiciones de aprobación del oral.** No las supongas: pueden cambiar
   de un examen a otro, por ejemplo «las dos preguntas conceptuales bien» o «al menos
   una». Con esas condiciones, mostrá qué alumnos quedarían con el oral aprobado y cuáles
   con el oral desaprobado según la planilla.
4. **Pedí que confirmen el resultado del oral y la nota que queda**, alumno por alumno o
   en bloque. No completes nada por tu cuenta.
5. Escribí lo confirmado en `ajustes_<materia>.csv`, en la carpeta de trabajo, y pasalo
   con `--ajustes`. Un ajuste por línea, `alumno;examen;nota;motivo`:
   - `alumno;ORAL-P2;APROBADO;oral 27/11, planilla C4-05`: con el desarrollo aprobado,
     el parcial vale el cuestionario.
   - `alumno;ORAL-P2;DESAPROBADO;oral 27/11, planilla C4-05`: queda regular (50).
   - `alumno;P2;75;motivo`: una nota confirmada para el examen, que reemplaza todo lo
     anterior. También vale `P1` o `TPI`.
   - `alumno;REGULAR;;motivo`: no puede promocionar.

   La primera línea es un comentario con las condiciones de aprobación, por ejemplo
   `# Oral P2: aprobado = las dos preguntas conceptuales bien (confirmado por X)`.
   Queda en la hoja Resumen del detalle. El archivo queda como registro de qué se
   confirmó.

Si alguna comisión no mandó la planilla, calculá igual: los alumnos que dependían del
oral para promocionar quedan **Pendiente**, con la línea vacía. En el resumen decí
cuántos son y de qué comisiones.

## Pasos

Los scripts usan el venv de tup-campus-navigator para bajar los datos, porque ese venv
tiene httpx, y el `python` del sistema para calcular, porque ese tiene openpyxl.

```bash
S=~/.claude/skills/cierre-notas-tupad/scripts
VENV=~/.claude/skills/tup-campus-navigator/.venv/Scripts/python.exe
cd "<carpeta de cierre>"

# 1. Bajar el calificador. Siempre fresco: un export viejo deja afuera notas cargadas después.
$VENV $S/bajar_calificador.py 74 _datos/calificador_74.json

# 2. Revisar cómo quedó clasificada cada instancia (P1 / P2 / TPI / EXT / excluir)
python $S/calcular_cierre.py _datos/calificador_74.json <acta.xlsx> Prog_1/Calculado Prog1 --solo-instancias

# 3. Calcular (agregá --ajustes ajustes_<materia>.csv si hubo oral; ver paso 0)
python $S/calcular_cierre.py _datos/calificador_74.json <acta.xlsx> Prog_1/Calculado Prog1
```

**El paso 2 no se saltea.** La clasificación se hace por el nombre del ítem: «primer
parcial», «segundo parcial», «trabajo integrador», «extraordinari», y se excluyen
«modelo», «simulacro» y «borrado». Si hay una instancia nueva o mal nombrada, se corrige
con `--instancias override.json`, por ejemplo
`{"23513": "P1", "23513_ext": true, "21534": "excluir"}`. Mostrale la tabla a la usuaria
si aparece algo raro, como una instancia extraordinaria con 0 notas cargadas cuando la
fecha ya pasó.

## Salidas (en `<carpeta>/Calculado/`)
- `<acta>_CALCULADO.xlsx`: copia del acta con la columna F completa, lista para importar.
  No pisa el acta original.
- `Detalle_cierre_<etiqueta>.xlsx`, con estas hojas:
  - **Cierre**: una fila por alumno del acta, con P1, P2 y TPI, la instancia de donde
    salió cada nota, si rindió extraordinaria, la condición, la nota 0 a 100, la
    calificación de Quinttos y el motivo.
  - **Resumen**
  - **En Moodle, no en el acta**
  - **Instancias**

## Antes de entregar
1. Revisá los cruces «parcial (revisar)»: cada nombre del acta contra el de Moodle.
2. Cruzá «no está en Moodle» con «En Moodle, no en el acta». A veces es la misma persona
   cargada con otro nombre, por ejemplo «PEREZ JUAN» en el acta y «PEREZ JUAN CARLOS» en
   Moodle. Eso lo confirma la usuaria; no se asume. Si confirma, se anota en `cruces_<materia>.csv` (una línea
   `APELLIDO NOMBRE del acta;email en Moodle;motivo`) y se recalcula con `--cruces`.
3. Si había una planilla de cierre anterior, compará y explicá cada cambio. La causa
   típica es un TPI corregido después del export anterior.
4. No cargues nada en Quinttos ni en Moodle: la importación la hace la profesora.

## Versión para tutores
Existe la skill gemela **cierre-notas-tutor** (github.com/CinRigoniG/cierre-notas-tutor),
que hace el mismo cálculo solo para la comisión del tutor. Usa estos mismos scripts con
`--comision C1-05` o `--mis-comisiones` en `bajar_calificador.py`, y `--comision` en
`calcular_cierre.py`; el acta es opcional y se pasa `-` si no hay. Las reglas y los
scripts tienen que ser **idénticos** en las dos: si cambiás algo acá, copiá
`reglas.md` y `scripts/*.py` a la del tutor y subí las dos.
