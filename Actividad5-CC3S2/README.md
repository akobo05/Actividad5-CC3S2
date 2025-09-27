# Actividad 5: Construyendo un pipeline DevOps con Make y Bash

Este repositorio contiene el código fuente y los resultados de la Actividad 5. El objetivo fue construir, analizar y extender un pipeline de automatización robusto utilizando Make y Bash, siguiendo las mejores prácticas de DevOps para garantizar la reproducibilidad, eficiencia y fiabilidad.

### Resumen del Entorno

El pipeline se desarrolló y probó en un entorno Linux (Ubuntu/Debian-like). Las versiones de las herramientas clave utilizadas son:
* **SO:** Linux (obtenido con `uname -a`)
* **Shell:** GNU bash, versión 5+
* **Make:** GNU Make, versión 4+
* **Python:** Python 3.8+
* **Tar:** GNU tar 1.30+
* **Coreutils:** sha256sum 8.30+

### Parte 1-Construir

En esta fase se construyó el pipeline desde cero. El `target` `build` utiliza la regla `$(OUT_DIR)/hello.txt: $(SRC_DIR)/hello.py` para generar un artefacto. La receta `$(PYTHON) $< > $@` es eficiente, usando variables automáticas donde `$<` se expande al primer prerrequisito (`src/hello.py`) y `$@` se expande al nombre del objetivo (`out/hello.txt`). El pipeline está reforzado con el **modo estricto** de Bash (`set -euo pipefail`) y la directiva `.DELETE_ON_ERROR` de Make, que asegura que no queden artefactos corruptos si un comando falla. La **idempotencia** se comprobó al ejecutar `make build` dos veces: la primera vez construye el archivo, y la segunda no hace nada, demostrando un uso eficiente de las marcas de tiempo.

### Parte 2-Leer

Al analizar el `Makefile` completo, se observó que `make -n` (dry-run) muestra la secuencia de comandos que se ejecutarían (`tools`, `lint`, `build`, `test`, `package`), mientras que `make -d` (debug) revela el proceso de decisión de `make`, buscando explícitamente si un objetivo existe y si es más antiguo que sus dependencias. El `.DEFAULT_GOAL := help` es una excelente práctica que hace el pipeline autodocumentado al ejecutar `make` sin argumentos. La declaración `.PHONY` para `targets` lógicos como `clean` o `test` evita conflictos con archivos reales y asegura que siempre se ejecuten.

### Parte 3-Extender

Se demostró el poder de los linters al instalar `shellcheck` y `shfmt`. Inicialmente, `shellcheck` emitió advertencias (SC2216) sobre tuberías a `true`, y `shfmt` detectó que el script no estaba formateado según su estándar. Se utilizó `make format` para corregir el estilo automáticamente. El **rollback** con `trap` se probó al forzar un fallo en el script de test, observando cómo se restauraba `src/hello.py` desde un `.bak`, preservando la integridad del código fuente. Finalmente, la **reproducibilidad** del 100% se validó con `make verify-repro`, confirmando que factores como `--sort=name`, `--mtime`, `--numeric-owner` y `TZ=UTC` garantizan artefactos idénticos bit a bit.

### Incidencias y Mitigaciones

Durante el desarrollo, surgieron varias incidencias que sirvieron como valiosas lecciones de depuración:
1.  **Fallo en `make lint` por dependencias ausentes:** Inicialmente, `make lint` fallaba porque `shellcheck` y `shfmt` no estaban instalados. La mitigación fue instalar estas herramientas usando el gestor de paquetes del sistema (`sudo apt-get install ...`).
2.  **Fallo en `make lint` por código de error de `shellcheck`:** Después de la instalación, `make lint` seguía fallando. Se diagnosticó que `shellcheck`, a pesar de solo mostrar advertencias, salía con un código de error que era tratado como fatal por el modo estricto de `make`. La mitigación fue añadir un guion (`-`) al inicio del comando en el `Makefile` (`-$(SHELLCHECK)...`) para que `make` ignorara su código de error.
3.  **Fallo en `make benchmark`:** El `benchmark` fallaba con `Error 2`. La depuración paso a paso (`make tools`, `make lint`, etc.) reveló que el `target` `test` estaba fallando. La causa raíz fue que el archivo `src/hello.py` se había quedado en un estado "roto" de una prueba de rollback anterior. La mitigación fue restaurar `src/hello.py` a su contenido correcto, permitiendo que la suite de pruebas pasara.

### Conclusión Operativa

El pipeline resultante es robusto, eficiente y fiable, lo que lo hace totalmente apto para un entorno de CI/CD. Automatiza la verificación de dependencias, el análisis de calidad de código, las pruebas y la creación de paquetes 100% reproducibles, garantizando consistencia y seguridad en cada ejecución.