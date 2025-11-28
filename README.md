# 🏎️ Git al Estilo F1 — Manual Esencial de Control de Versiones

![Portada del Manual](image/banner.png)

---

## 🏁 Índice

1. [Introducción: Tu Pista de Carrera](#introducción-tu-pista-de-carrera)
2. [Fundamentos de Git: El Motor](#fundamentos-de-git-el-motor)
3. [Filosofía Git‑F1: El Equipo y la Estrategia](#filosofía-git‑f1-el-equipo-y-la-estrategia)
4. [Uso Básico de Git: Primeras Vueltas](#uso-básico-de-git-primeras-vueltas)
5. [Flujo de Trabajo: La Vuelta Rápida Recomendada](#flujo-de-trabajo-la-vuelta-rápida-recomendada)
6. [Resolución de Conflictos: Accidentes y Reparaciones](#resolución-de-conflictos-accidentes-y-reparaciones)
7. [Telemetría y Auditoría: El Análisis Post-Carrera](#telemetría-y-auditoría-el-análisis-post-carrera)
8. [Mantenimiento y Colaboración: El Espíritu de Equipo](#mantenimiento-y-colaboración-el-espíritu-de-equipo)
9. [Apéndices: Caja de Herramientas](#apéndices-caja-de-herramientas)

---

## 1. 🚦 Introducción: Tu Pista de Carrera

### 1.1 ¿Por qué este manual?
Este manual es tu **guía completa** para usar Git como un profesional. Va desde los **fundamentos** hasta las **tácticas avanzadas** para que tú y tu equipo trabajen con **estabilidad, trazabilidad y eficiencia**. Queremos que tu historial de versiones sea tan **limpio y confiable** como el historial de un auto de carreras.

### 1.2 ¿Qué cubrimos?
* Trabajar con repositorios **locales y remotos**.
* Crear, seguir y gestionar **ramas (branches)**.
* Dominar `commits`, `staging`, `merges`, `rebases` y **resolver conflictos**.
* Auditar cambios y mantener un **historial impecable**.

> ⚠️ **Limitación:** Este manual se centra en el **flujo de trabajo** del desarrollador. No cubre temas de infraestructura como configuración avanzada de servidores Git, pipelines CI/CD o *hooks* complejos.

### 1.3 ¿Para quién es?
* **Desarrolladores** con experiencia básica en Git que buscan estandarizar y mejorar.
* **Equipos** que quieren un *workflow* **común y eficiente**.
* Cualquiera que desee entender la **arquitectura interna** de Git para tomar **decisiones técnicas sólidas**.

### 1.4 Convenciones Rápidas
| Elemento | Significado |
| :--- | :--- |
| `código monoespaciado` | **Comandos** o **sintaxis** exacta de Git. |
| **Negrita** | Concepto **clave** o **palabra importante**. |
| ⚠️ **Advertencia** | Riesgo, error común o **consecuencia importante**. |
| > 💡 **Tip** | Recomendación o **buena práctica** para la eficiencia. |

---

## 2. ⚙️ Fundamentos de Git: El Motor

### 2.1 ¿Qué es Git, realmente?
Git es un **sistema de control de versiones distribuido**. Piensa en él como una **máquina del tiempo** que toma fotos de todo tu proyecto. Es la herramienta estándar de la industria porque:
* Permite trabajo **distribuido y *offline***.
* Facilita la creación de **múltiples líneas de desarrollo (ramas)** independientes.
* Crea un **historial completo e inmutable**.
* Es **eficiente** al almacenar solo los cambios, no copias completas (mediante el uso de **snapshots**).

### 2.2 La Arquitectura Interna: Piezas Clave
Git no guarda archivos; guarda **objetos**. Entender esto ayuda a tomar mejores decisiones:
* **Blobs:** El contenido puro del archivo.
* **Trees:** La estructura del directorio (qué archivos están dónde).
* **Commits:** Apunta a un **Tree** y guarda información (quién, cuándo, por qué).
* **Tags:** Marcadores para **Commits** importantes (ej: una versión oficial).

> 💡 **Tip:** Git solo guarda el **Blob** una vez. Si un archivo no cambia entre *commits*, solo reutiliza la referencia, lo que **optimiza el espacio**.

### 2.3 Terminología Esencial (El Vocabulario del Pit Wall)
| Término | Concepto Clave | Metáfora F1 |
| :--- | :--- | :--- |
| **Snapshot** | El estado completo del proyecto en un momento dado. | La foto del coche antes de cada carrera. |
| **Commit** | Un **registro inmutable** de un **Snapshot** y sus metadatos. | Un **punto de guardado** seguro y oficial. |
| **Branch (Rama)** | Una **línea independiente** de desarrollo. | Un **carril** distinto para probar mejoras. |
| **HEAD** | El **Commit activo** en el que estás trabajando. | La **posición actual** de tu coche en la pista. |
| **Staging Area** | El área donde **preparas** y seleccionas los cambios para el próximo Commit. | El **Pit Box**, donde el equipo revisa las piezas antes de la carrera. |
| **Remote (Remoto)** | El repositorio **compartido** (ej: GitHub, GitLab). | El **Pit Wall**, donde reside la verdad oficial del equipo. |
| **Merge / Rebase** | Formas de **integrar** los cambios de una rama a otra. | Un **cambio de carril** controlado. |
| **Conflict** | Divergencia en los cambios que requiere **resolución manual**. | Un **accidente** o **toque** entre coches. |
| **Tag (Etiqueta)** | Un marcador fijo para un Commit importante. | La **bandera** de un hito (ej: Campeón de la Temporada). |

---

## 3. 🏎️ Filosofía Git‑F1: El Equipo y la Estrategia

### 3.1 La Metáfora F1 en Detalle
Decidí usar esta metáfora para que el *workflow* sea **intuitivo**:

* **Pista Principal (`main`/`master`):** La rama estable y probada. **Siempre debe estar lista para producción.**
* **Coche (`Working Directory`):** Tu código actual, **volátil** y en edición.
* **Pit Box (`Staging Area`):** Tu control de calidad. Aquí **solo pones** lo que está listo para ser guardado.
* **Commit:** La **entrega de telemetría** del coche. Es un punto de guardado **seguro e inmutable**.
* **Pit Wall (`Remote Repository`):** El repositorio compartido. Es la **fuente única de verdad** para el equipo.
* 💡 **Metáfora de Integración:** El **Merge** o el **Rebase** (Sección 5) son la **Puesta a Punto** final, donde se alinean las piezas probadas para la carrera principal.

### 3.2 Principios del Workflow: Estrategia Ganadora
1. **Aísla Tareas:** Cada tarea, *feature* o *bug* va en su **propia rama** de desarrollo.
2. **Commits Atómicos:** Cada *commit* debe ser una **unidad funcional y lógica**. Si un *commit* hace muchas cosas, es difícil de auditar y revertir.
3. **Historial Limpio (Rebase):** Usa `rebase` para **mantener un historial lineal** y eliminar *commits* innecesarios **en ramas locales**, evitando el desorden antes de la integración.
4. **Revisión Obligatoria:** **Nunca** integres a la rama principal sin una **Pull Request (PR)** y la revisión de al menos un compañero.

### 3.3 Normas de Estilo: El Uniforme del Equipo
* **Nombres de Ramas:** Deben ser **descriptivos y concisos**.
    * `feature/nombre-de-la-nueva-funcionalidad`
    * `fix/nombre-del-bug-corregido`
    * `hotfix/nombre-del-problema-critico`
* **Mensajes de Commit:** Usa **Conventional Commits** (o similar) para la estandarización. Esto mejora la **trazabilidad** y la **generación automática de *changelogs***.
    * `feat: Agrega formulario de contacto con validación.`
    * `fix: Corrige error de tipeo en variable de entorno.`

---

## 4. 🛠️ Uso Básico de Git: Primeras Vueltas

### 4.1 Empezando: Inicializar y Clonar
* **`git init`**: Crea un nuevo repositorio Git en la carpeta actual.
* **`git clone <url>`**: Descarga una copia completa de un repositorio remoto.

### 4.2 Inspección: ¿Cómo está mi coche?
* **`git status`**: Muestra el estado del **Working Directory** y el **Staging Area**. Úsalo constantemente.
* **`git diff`**: Muestra los cambios **NO** añadidos al Staging.
* **`git diff --staged`**: Muestra los cambios **LISTOS** para el Commit.

### 4.3 Preparar Cambios: Entrando al Pit Box
* **`git add <archivo>`**: Añade un archivo específico al Staging Area.
* **`git add .`**: Añade **TODOS** los archivos modificados o nuevos al Staging Area.
* **`git add -p`**: Permite **seleccionar cambios parciales** para añadir solo algunas líneas. ¡Recomendado para *commits* atómicos!

### 4.4 Guardar Cambios: El Commit
* Confirma los cambios preparados en el **Staging Area** con un mensaje.

```bash
git commit -m "feat: Descripción clara del cambio"
```

### 4.5 Gestión de Ramas: La Estrategia
* **`git checkout -b <rama>`**: Crea una nueva rama y cambia inmediatamente a ella (versión antigua).
* **`git switch -c <rama>`**: Crea y cambia a una nueva rama (versión Git ≥2.23, **más clara**).
* **`git checkout <rama>`**: Cambia a una rama existente.
* **`git branch -d <rama>`**: Elimina la rama **local** (solo si ya se ha fusionado).


### 4.6 Visualización de Historial: Revisor de Telemetría
* Mira la historia de *commits*.

```bash
git log
git log --oneline --graph --all # La vista del "circuito" más clara
git show <hash-commit>          # Muestra los detalles de un Commit específico
```

---

## 5. 🚀 Flujo de Trabajo: La Vuelta Rápida Recomendada

### 5.1 Sincroniza con la Pista Principal
* Asegúrate de que tu rama **`main`** local esté al día con el **Pit Wall** (`origin/main`) antes de iniciar una nueva tarea.
* **`git checkout main`**: Cambia a la rama principal.
* **`git pull origin main`**: Descarga y fusiona (merge) los últimos cambios remotos.

### 5.2 Crea tu Propia Ruta (Rama)
* **Nunca** trabajes directamente en `main`. Aísla tu tarea en una nueva rama con un nombre descriptivo (`feature/` o `fix/`).
* **`git switch -c feature/nombre-de-la-tarea`**: Crea y cambia inmediatamente a tu nueva rama.

### 5.3 Desarrollo y Haz Commits Atómicos
* Trabaja. Luego, **revisa, prepara y guarda** frecuentemente, asegurando que cada commit sea una unidad funcional.
* **`git status`**: Revisa el estado de tu código.
* **`git add <archivo-relevante>`**: Prepara solo los archivos que corresponden a esta unidad funcional.
* **`git commit -m "fix: Corregido error de validación"`**: Guarda los cambios con un mensaje claro y estandarizado.

### 5.4 Sincroniza y Prepara la Integración
* Antes de publicar tu rama, integra los últimos cambios de `main` en tu rama usando **`rebase`** para mantener un historial lineal y limpio.
* **`git fetch origin`**: Descarga los cambios de telemetría del remoto.
* **`git rebase origin/main`**: Pone tus *commits* **después** de los de `main` (reescribiendo tu historia local).
* **`git push origin feature/nombre-tarea`**: Sube tu rama al Pit Wall (repositorio remoto).

### 5.5 Pull Request (PR)
* Crea una **Pull Request** para que tu código sea **revisado** por el equipo **antes** de fusionarse con `main`. La PR es el control de calidad final.

---

## 6. 💥 Resolución de Conflictos: Accidentes y Reparaciones

### 6.1 Advertencia Crítica sobre Rebase
* ⚠️ **Advertencia Crítica:** **NUNCA** uses **`git rebase`** en ramas que **ya han sido publicadas** y son compartidas por otros. Reescribir la historia es peligroso e irresponsable en ramas colaborativas.

### 6.2 ¿Qué es un Conflicto?
* Ocurre cuando Git **no sabe** qué versión de una línea de código mantener, ya que ha sido modificada por **dos ramas diferentes** de manera simultánea. Requiere tu intervención manual.

### 6.3 Detectar y Resolver Manualmente
* **Detectar el problema**: Git te avisará inmediatamente de los archivos afectados.
* **`git status`**: Úsalo para ver qué archivos están en estado de conflicto.
* **Resolver el código**: Abre el archivo con conflicto. Verás marcadores de Git. **Elimina** los marcadores (`<<<<<<<`, `=======`, `>>>>>>>`) y deja solo el código correcto y final.
* **Estructura del conflicto**: Al abrir el archivo, verás esto. La clave es **eliminar** los marcadores y escoger el código final.
```text
<<<<<<< HEAD
// Tu versión actual (Coche en pista)
=======
// La versión que estás integrando (Pit Wall)
>>>>>>> feature/nombre-rama
```
* **Finalizar la operación**: Marca el archivo como resuelto y continúa la operación que lo originó.
* **`git add <archivo-conflictivo-resuelto>`**: Marca el archivo como resuelto.
* **`git rebase --continue`**: Si la operación original fue un `rebase`.
* **`git commit`**: Si la operación original fue un `merge`.


### 6.4 Recuperación: Volviendo al Garaje
* Estos comandos te permiten deshacer cambios o inspeccionar la historia cuando algo sale mal.
* **`git reset HEAD~1`**: **Deshace** el último *commit* local (el cambio sigue en *Working Directory*).
* **`git revert <hash>`**: **Crea un nuevo commit** que **deshace** el efecto del *commit* especificado. **Seguro para historia compartida** porque no reescribe.
* **`git reflog`**: Muestra un **registro de todos los movimientos** de tu `HEAD`. **Tu paracaídas si te pierdes.**
* **`git checkout <hash>`**: Te permite **inspeccionar** cualquier punto en la historia (entras en estado *detached HEAD*).

---

## 7. 🔎 Telemetría y Auditoría: El Análisis Post-Carrera

### 7.1 Comandos de Inspección del Historial
* Estos comandos te permiten revisar la historia del proyecto como si leyeras los datos de telemetría de la carrera.
* **`git log --oneline --graph --all`**: La **vista definitiva** del historial de ramas y *commits*. Muestra una vista gráfica compacta de todas las ramas.
* **`git diff <commit1> <commit2>`**: Compara **exactamente** qué ha cambiado línea por línea entre dos puntos de la historia (dos *commits* o ramas).
* **`git show <hash-commit>`**: Muestra todos los **detalles** de un único *commit* (autor, mensaje completo, fecha y el *diff* del cambio).

### 7.2 Marcado de Versiones (Tags)
* Los *tags* son marcadores fijos que se usan para señalar hitos importantes, como una versión de software estable (release).
* **`git tag -a v1.0 -m "Versión estable"`**: **Crea** un marcador (etiqueta) para la versión `v1.0` con un mensaje descriptivo.
* **`git push origin --tags`**: **Publica** las etiquetas creadas en el repositorio remoto, ya que los *tags* locales no se envían automáticamente.

---

## 8. 🤝 Mantenimiento y Colaboración: El Espíritu de Equipo

### 8.1 Principios de Mantenimiento y Colaboración
* 💡 **Tip Clave:** El código limpio es tan importante como el historial limpio. Mantén ambos.
* **Establece Estándares**: La consistencia en **nombres de ramas** y **mensajes de commit** reduce errores, mejora la comprensión y acelera la auditoría.
* **Revisión de Código (PRs)**: La **Pull Request** no es opcional; es la **prueba de calidad** y el **intercambio de conocimiento** esencial del equipo.
* **Documenta con el Código**: Los *commits* y las *Pull Requests* son **documentación viva**. La documentación en archivos (ej: *README*) debe mantenerse **sincronizada** con el código.
* **Limpia tu Historial**: Antes de una PR, usa **`git rebase -i`** (interactivo) para **combinar *commits* pequeños** o corregir mensajes, dejando una historia **limpia y lineal**.
* **Elimina Ramas Obsoletas**: Una vez que una rama se fusiona, **elimínala** tanto local como remotamente para mantener limpio el repositorio. El historial de los cambios ya permanece en `main`.

---

## 9. 🧰 Apéndices: Caja de Herramientas

### 9.1 Glosario Esencial
* **Commit**: Un punto de guardado inmutable del estado del proyecto.
* **Branch**: Una línea de desarrollo aislada para nuevas funcionalidades o correcciones.
* **HEAD**: Tu posición actual dentro del historial de *commits* (el *commit* activo).
* **Staging Area**: El área de preparación donde se seleccionan los cambios antes de confirmarlos.
* **Merge/Rebase**: Mecanismos utilizados para integrar cambios de una rama a otra.
* **Conflict**: Divergencia en el código que requiere resolución manual por parte del desarrollador.
* **Tag**: Un marcador de referencia fijo y simbólico para un *commit* importante, como una versión estable.

### 9.2 Cheat Sheet de Comandos Frecuentes
* **`git init`**: Comenzar un nuevo repositorio Git local.
* **`git clone`**: Descargar una copia completa de un repositorio remoto.
* **`git status`**: Inspeccionar el estado de los archivos en el Working Directory y Staging Area.
* **`git add .`**: Preparar todos los cambios para el próximo *commit*.
* **`git commit -m "..."`**: Guardar los cambios preparados.
* **`git switch -c <rama>`**: Crear y/o cambiar a una rama de desarrollo.
* **`git merge <rama>`**: Fusionar ramas, manteniendo la historia no lineal.
* **`git rebase <rama>`**: Reescribir la historia, integrando cambios de forma lineal.
* **`git log --graph`**: Ver el historial de *commits* con una representación visual de las ramas.
* **`git diff`**: Comparar cambios entre diferentes estados (ej. Working Directory vs. Staging).
* **`git tag v1.0`**: Marcar una versión estable del código.

### 9.3 Recursos Externos
* [Documentación oficial Git](https://git-scm.com/doc) (La referencia técnica y completa).
* [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials) (Excelente guía visual para flujos de trabajo).
* [Conventional Commits](https://www.conventionalcommits.org/) (Estándar de mensajes para commits claros).
* [GitHub Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf) (Tabla rápida de comandos esenciales).

---



