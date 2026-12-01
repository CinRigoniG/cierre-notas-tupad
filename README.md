# cierre-notas-tupad

Skill de Claude Code que calcula la nota final de cierre de cursada de **Programación I y II (TUPaD)**. Toma las notas del calificador de Moodle (tup.sied) y arma dos planillas:
- la planilla de importación de Quinttos;
- un detalle por alumno que se puede auditar.

Las reglas de cierre están en [`reglas.md`](reglas.md).

## Requisitos
1. **La skill [tup-campus-navigator](https://github.com/Group-Active-IA/Skill-Moodle)**, instalada con su `install.sh` y con tu usuario del campus. Esta skill usa su cliente de Moodle y sus credenciales, y no guarda ninguna propia.
2. **La librería openpyxl de Python:** `pip install openpyxl`.
3. **Un rol en el curso que pueda ver el calificador completo**, por ejemplo profesor o coordinación.

## Instalación
Desde Git Bash:
```bash
git clone https://github.com/CinRigoniG/cierre-notas-tupad ~/.claude/skills/cierre-notas-tupad
```
Después reiniciá Claude Code.

Para actualizar a la última versión de las reglas:
```bash
git -C ~/.claude/skills/cierre-notas-tupad pull
```

## Uso
En Claude Code, escribí «cerrá Prog 1» o «calculá las notas finales de Prog 2» y pasale el acta de Quinttos, el archivo `importacion_calificaciones_*.xlsx`.

Las reglas las mantiene la profesora a cargo. No las cambies en tu copia: si notás algo, avisá, para que todo el equipo calcule igual.
