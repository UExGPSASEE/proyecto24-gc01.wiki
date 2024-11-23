# 📈 Gestión del Proyecto por Miembro del Equipo - Práctica 3

## 📌 Introducción
Este informe refleja el proceso del desarrollo del proyecto. Se describe cómo se han gestionado las tareas mediante **JIRA**, analizando la planificación, la ejecución de las iteraciones, y las métricas obtenidas a través de los informes generados en la herramienta. Además, se detalla el aporte de cada miembro del equipo.

## 🛠️ Metodología de Trabajo del Equipo

Durante el desarrollo del proyecto, cada miembro del equipo se ha especializado en un componente específico, asumiendo la responsabilidad de las subtareas asociadas a dicho componente. Esto nos ha permitido maximizar la eficiencia y el enfoque en los Sprints. A continuación, se detalla la asignación de componentes:

- **👤 Aarón Manzano Mateos**: Responsable del desarrollo del microservicio **Additional Info**, abarcando funcionalidades relacionadas con la gestión de visualizaciones, calificaciones y recomendaciones. Aarón se ha encargado tanto de la implementación de la lógica y endpoints, como del testing exhaustivo de las funcionalidades desarrolladas.

- **👤 Guillermo Bermejo Babiano**: Encargado de la **Interfaz Gráfica** del proyecto, desarrollando componentes en React para la interacción del usuario con las funcionalidades del sistema. Esto incluye desde la integración con los microservicios hasta la creación de interfaces intuitivas y amigables para los usuarios.

- **👤 Ángel Macías Barro**: Responsable del microservicio **Contents**, que gestiona todo lo relacionado con los metadatos y el contenido multimedia. Ángel se ha centrado en la implementación de endpoints para la gestión de contenidos, así como en el desarrollo de filtros y búsquedas avanzadas.

- **👤 David Gordillo Burrero**: Responsable del microservicio **Users**, encargado de la gestión de usuarios y perfiles. Esto incluye la creación y manejo de perfiles de usuario, así como las funcionalidades relacionadas con listas de favoritos, "ver más tarde" y "visto recientemente".

Cada miembro ha trabajado en sintonía con los demás para garantizar la integración entre los diferentes componentes y microservicios. A través de reuniones regulares, revisiones de código y el uso de herramientas como JIRA y GitHub, hemos mantenido una colaboración efectiva y organizada durante todo el desarrollo del proyecto.

---

## 📈 Progreso y Planificación del Desarrollo

El desarrollo del proyecto ha seguido una planificación iterativa basada en **Sprints**, utilizando **JIRA** como herramienta principal para la gestión de tareas y subtareas. A continuación, se detalla cómo ha progresado el desarrollo y cómo se ha estructurado la planificación:

### 📅 Planificación de las Iteraciones

### ⚙️ Sprint 1
Durante esta iteración inicial, el equipo se centró en establecer las bases del proyecto. Esto incluyó:
- **Definición de los microservicios principales**: Additional Info, Contents, Users, e Interfaz Gráfica.
- **Implementación inicial** de funcionalidades clave:
  - **HU1**: Reproducir contenido multimedia.
  - **HU2**: Seleccionar contenido para reproducir.
  - **HU3**: Controlar parámetro de reproducción.
  - **HU4**: Continuar desde donde lo dejé.
  - **HU5**: Añadir nuevo contenido al catálogo.
  - **HU6**: Asignar metadatos al contenido.
- Diseño preliminar de la interfaz gráfica con la preparación de componentes React iniciales.
- Las tareas fueron distribuidas según la especialización de cada miembro, garantizando un avance equilibrado en todas las áreas.

### ⚙️ Sprint 2
En esta fase, se avanzó en el desarrollo de funcionalidades clave relacionadas con la gestión del catálogo.
- **Historias de usuario** cubiertas:
  - **HU7**: Editar metadatos.
  - **HU8**: Eliminar contenido del catálogo.
  - **HU9**: Gestionar estado del contenido.

### ⚙️ Sprint 3
Este Sprint se centró en incorporar funcionalidades avanzadas relacionadas con la personalización y perfiles de usuario.
- **Historias de usuario** cubiertas:
  - **HU10**: Buscar contenido por parámetro.
  - **HU11**: Añadir contenido a favoritos.
  - **HU12**: Añadir contenido a ver más tarde.
  - **HU13**: Ver y gestionar listas de favoritos y "ver más tarde".
  - **HU14**: Crear un perfil personalizado.
  - **HU15**: Gestionar varios perfiles personalizados en una cuenta.
  - **HU16**: Cambiar de perfil.
  - **HU17**: Recibir recomendaciones personalizadas por perfil.
  - **HU18**: Mostrar listo de "visto recientemente".
- Estas funcionalidades permitieron una mayor interacción de los usuarios con el sistema, promoviendo una experiencia más dinámica y personalizada.

### ⚙️ Sprint 4
En esta última iteración, se priorizó el refinamiento del sistema y la adición de nuevas características.
- **Historias de usuario** cubiertas:
  - **HU19**: Filtrar contenido por uno o varios géneros.
  - **HU20**: Ver la lista de géneros.
  - **HU21**: Calificar contenido.
  - **HU22**: Ver reseña de contenido.
- Se optimizaron funcionalidades existentes y se integraron componentes finales para garantizar una experiencia completa para los usuarios.

---

### 🛠️ Herramientas Utilizadas en el Proceso

- **JIRA**: Se utilizó para planificar, priorizar y realizar un seguimiento detallado de todas las subtareas. Los informes generados ayudaron a evaluar el progreso del equipo en cada iteración.
- **GitHub**: Se empleó para la gestión del código fuente, con ramas dedicadas para cada funcionalidad específica. El uso de **GitHub Actions** permitió automatizar procesos como las pruebas y despliegues.
- **Project Libre**: Sirvió para migrar y ajustar la planificación general, ofreciendo una visión macro del progreso del proyecto.

### 📊 Análisis del Progreso

- **División del Trabajo**: Cada miembro asumió la responsabilidad de su componente, lo que permitió un progreso paralelo en diferentes áreas del proyecto.
- **Iteraciones Sucesivas**: La planificación iterativa permitió abordar de manera progresiva la complejidad del proyecto, empezando con bases sólidas y añadiendo funcionalidades más avanzadas en cada Sprint.
- **Colaboración Activa**: Las reuniones semanales fueron fundamentales para resolver bloqueos, sincronizar avances y tomar decisiones conjuntas sobre el desarrollo.

En conjunto, la combinación de una planificación estratégica, el uso de herramientas adecuadas y la dedicación del equipo ha permitido alcanzar los objetivos establecidos dentro de los plazos propuestos.

---

### 📚 Subtareas cubiertas por cada miembro del equipo

#### 👤 Aarón Manzano Mateos
**Responsable de:** Subtareas correspondientes a los Sprints 1, 3 y 4 (Microservicio Additional Info).
 
**Subtareas realizadas:**
- **ST2:** 👁️ Crear lógica para registrar visualizaciones.
- **ST9:** 🔄 Crear endpoint para registrar la última posición de reproducción.
- **ST51:** ⭐ Crear endpoint para añadir calificaciones.
- **ST42:** ✨ Implementar lógica de recomendaciones basadas en la lista de favoritos.
- **ST43:** 📩 Crear endpoint para obtener recomendaciones.
- **ST73:** 🔍 Testing - Registro de visualizaciones.
- **ST74:** 🔍 Testing - Registro de última posición de reproducción.
- **ST75:** 🔍 Testing - Funcionalidad de recomendaciones.
- **ST76:** 🔍 Testing - Obtención de reseñas.

---

#### 👤 Guillermo Bermejo Babiano
**Responsable de:** Subtareas correspondientes a los Sprints 1, 2, 3 y 4 (Interfaz de usuario).

**Subtareas realizadas:**
- **ST16:** ✏️ Crear interfaz de edición de metadatos.
- **ST3:** 🎥 Crear e integrar componente de reproducción de contenido en React con datos del backend.
- **ST17:** ✔️ Implementar validación y envío de datos editados al backend.
- **ST6:** 📄 Crear interfaz de selección de contenido.
- **ST7:** ▶️ Implementar navegación hacia la pantalla de reproducción.
- **ST19:** ❌ Implementar botón de eliminación y confirmar acción.
- **ST8:** 🎛️ Implementar controles para reproducción (play, pause, volumen, etc.).
- **ST21:** 🔄 Crear controles para gestión de estados.
- **ST10:** ▶️ Implementar lógica para reanudar contenido desde la última posición.
- **ST48:** 🔍 Crear filtros de selección de género.
- **ST50:** 📋 Crear componente React de lista de géneros.
- **ST52:** ⭐ Crear formulario o control de calificación y enviar calificación al backend.
- **ST12:** 📝 Crear y enviar formulario para añadir contenido.
- **ST54:** 💬 Crear sección para mostrar reseñas e integrar datos obtenidos desde el backend.
- **ST14:** 🔍 Mostrar metadatos relevantes en la interfaz de detalle de contenido.
- **ST23:** 🔍 Crear barra de búsqueda y filtros.
- **ST24:** 📡 Integrar llamada a la API de búsqueda y mostrar resultados.
- **ST27:** ❤️ Implementar botón para marcar contenido como "Favorito" e integrar llamadas al backend.
- **ST30:** ⏱️ Crear botón para agregar a "Ver más tarde".
- **ST31:** 🔄 Manejar el estado de la lista en la interfaz.
- **ST33:** 📋 Crear pantalla de gestión de listas.
- **ST34:** 🔗 Implementar interacción con la API para actualizar las listas.
- **ST36:** 👤 Implementar formulario de creación de perfil y enviar datos al backend.
- **ST38:** 👥 Implementar interfaz de gestión de perfiles (añadir, editar, eliminar) y enviar cambios con el backend.
- **ST40:** 🎭 Añadir controles para seleccionar un perfil activo.
- **ST41:** 🔄 Actualizar vistas y datos según el perfil seleccionado.
- **ST44:** 📊 Mostrar recomendaciones personalizadas en la pantalla de inicio.
- **ST46:** 📺 Crear sección de "Visto recientemente".

---

#### 👤 Ángel Macías Barro
**Responsable de:** Subtareas correspondientes a los Sprints 1, 2, 3 y 4 (Microservicio Contents).

**Subtareas realizadas:**
- **ST15:** 🗂️ Implementar endpoint para actualizar metadatos.
- **ST1:** 📦 Implementar endpoint para recuperar detalles del contenido a reproducir.
- **ST4:** 🔍 Implementar lógica de consulta para listar el contenido disponible.
- **ST5:** 🔍 Soporte de consulta por ID para obtener metadatos.
- **ST18:** 🗑️ Crear endpoint para eliminar contenido.
- **ST20:** 🔄 Crear lógica para cambiar el estado del contenido.
- **ST47:** 🔍 Implementar lógica de filtro por géneros.
- **ST49:** 📜 Crear endpoint para obtener la lista de géneros.
- **ST11:** 📝 Crear endpoint para añadir nuevo contenido.
- **ST13:** 🔄 Implementar lógica para almacenar y actualizar metadatos.
- **ST22:** 🔍 Implementar endpoint de búsqueda por parámetros.
- **ST55:** 🔍 Testing - Recuperar detalles del contenido.
- **ST56:** 🔍 Testing - Listar el contenido disponible.
- **ST57:** 🔍 Testing - Añadir nuevo contenido.
- **ST58:** 🔍 Testing - Actualizar metadatos.
- **ST59:** 🔍 Testing - Eliminar contenido disponible.
- **ST60:** 🔍 Testing - Cambiar el estado del contenido.
- **ST61:** 🔍 Testing - Buscar por parámetro.
- **ST62:** 🔍 Testing - Filtrar por géneros.
- **ST63:** 🔍 Testing - Ver lista de géneros.

---

#### 👤 David Gordillo Burrero
**Responsable de:** Subtareas correspondientes al Sprint 3 (Microservicio Users).

**Subtareas realizadas:**
- **ST25:** ❤️ Crear endpoint para añadir contenido a la lista de "Favoritos".
- **ST26:** ❤️ Crear lógica de almacenamiento para favoritos por usuario.
- **ST28:** ⏱️ Crear endpoint para añadir contenido a la lista de "Ver más tarde".
- **ST29:** 🕒 Implementar lógica de almacenamiento para lista "Ver más tarde".
- **ST32:** 📋 Crear endpoint para listar y eliminar elementos de las listas de "Favoritos" y "Ver más tarde".
- **ST35:** 👥 Crear endpoint para crear perfiles de usuario (Microservicio Usuarios).
- **ST37:** 🔗 Crear lógica para asociar múltiples perfiles a una cuenta.
- **ST39:** 🔄 Crear endpoint para el cambio de perfil de usuario.
- **ST45:** 🕰️ Crear lógica para almacenar y consultar lista "Visto recientemente".
- **ST66:** 🔍 Testing - Lógica de almacenamiento en lista de "Favoritos".
- **ST67:** 🔍 Testing - Lógica de almacenamiento en lista "Ver más tarde".
- **ST68:** 🔍 Testing - Lógica para listar y eliminar elementos de las listas "Ver más tarde" y "Favoritos".
- **ST69:** 🔍 Testing - Lógica crear perfiles de usuario.
- **ST70:** 🔍 Testing - Lógica para operaciones CRUD de perfiles.
- **ST71:** 🔍 Testing - Lógica de operaciones de usuario.
- **ST72:** 🔍 Testing - Lógica lista de "Visto recientemente".

---

# 📊 Informes de JIRA

A continuación, se presenta una serie de diagramas generados a partir de JIRA, que ilustran el progreso del equipo a través de los Sprints. Estos informes permiten analizar aspectos clave como la velocidad del equipo, el trabajo completado y el trabajo pendiente, proporcionando una visión clara del desempeño y la gestión del proyecto.

### Informe de Velocidad:

El Informe de Velocidad muestra la capacidad del equipo para completar trabajo durante los Sprints, representando el promedio de las estimaciones totales completadas en cada iteración.

![Informe de Velocidad](https://github.com/user-attachments/assets/92a242f0-3ad4-43f8-98e2-48f83a498398)

- **Leyenda**:
  - 🔘 **Confirmado (Barra gris)**: Representa la estimación total de trabajo planeado al inicio del Sprint.
  - 🟢 **Completado (Barra verde)**: Refleja el trabajo efectivamente realizado al final del Sprint.

#### Análisis del Diagrama:
Este informe muestra una evolución positiva a lo largo de los Sprints. El equipo ha mantenido una consistencia notable entre el trabajo planeado y el completado, lo que sugiere una buena capacidad de planificación y ejecución. En algunos Sprints, el trabajo completado incluso supera lo planeado, destacando un desempeño excepcional por parte del equipo.

### Informe de Trabajo Completado:

El Informe de Trabajo Completado refleja cómo el equipo ha gestionado las tareas durante los Sprints, permitiendo evaluar el alcance del trabajo realizado en comparación con la planificación inicial.

#### Informe de Trabajo Completado - Sprint 1
![Informe de Trabajo Completado - Sprint 1](https://github.com/user-attachments/assets/19c38ae2-f5c6-4c8c-911f-dc2504fb2104)

#### Informe de Trabajo Completado - Sprint 2
![Informe de Trabajo Completado - Sprint 2](https://github.com/user-attachments/assets/e48b6e97-c616-4e10-adb5-d4995ae8e140)

#### Informe de Trabajo Completado - Sprint 3
![Informe de Trabajo Completado - Sprint 3](https://github.com/user-attachments/assets/ae8372b4-33ef-497f-b560-efabb8f4c1fd)

#### Informe de Trabajo Completado - Sprint 4
![Informe de Trabajo Completado - Sprint 4](https://github.com/user-attachments/assets/821edf6f-e403-4497-b249-16207885c033)

- **Leyenda**:
  - 🟢 **Línea verde (Trabajo completado)**: Representa las horas de trabajo realizadas.
  - 🔘 **Línea gris (Directriz)**: Indica el ritmo ideal de evolución del Sprint.
  - 🔴 **Línea roja (Alcance del trabajo)**: Muestra las horas de trabajo planificadas inicialmente.

#### Análisis del Diagrama:
Cada gráfico refleja el progreso específico de un Sprint. En general, el equipo ha mantenido un progreso alineado con la directriz ideal, completando las tareas dentro del alcance planeado. Esto denota una buena sincronización entre la planificación y la ejecución, minimizando desviaciones significativas. El éxito se refleja especialmente en los Sprints 3 y 4, donde el trabajo completado alcanzó el objetivo previsto.

### Informe de Trabajo Pendiente:

El Informe de Trabajo Pendiente permite analizar cuánto trabajo queda por completar durante los Sprints. Este informe es útil para identificar cuellos de botella y evaluar la probabilidad de finalizar las tareas a tiempo.

#### Informe de Trabajo Pendiente - Sprint 1
![Informe de Trabajo Pendiente - Sprint 1](https://github.com/user-attachments/assets/db5fe3ef-a686-4729-8bae-be24fcade54e)

#### Informe de Trabajo Pendiente - Sprint 2
![Informe de Trabajo Pendiente - Sprint 2](https://github.com/user-attachments/assets/3a90eb90-3814-4e6c-99e9-3325fd8526fd)

#### Informe de Trabajo Pendiente - Sprint 3
![Informe de Trabajo Pendiente - Sprint 3](https://github.com/user-attachments/assets/66f086c2-27f3-4778-8928-84fb1b96a722)

#### Informe de Trabajo Pendiente - Sprint 4
![Informe de Trabajo Pendiente - Sprint 4](https://github.com/user-attachments/assets/dcfa19ee-5a8b-4334-a3fd-b19450ae1a34)


- **Leyenda**:
  - 🔴 **Línea roja (Trabajo restante)**: Representa la cantidad de trabajo que queda por realizar.
  - 🔘 **Línea gris (Línea de guía)**: Indica el ritmo ideal hacia la finalización del Sprint.

#### Análisis del Diagrama:
El progreso del equipo en cada Sprint refleja una reducción constante del trabajo pendiente. En la mayoría de los casos, la línea roja se acerca a la línea de guía ideal, destacando la eficiencia del equipo para cumplir con los objetivos propuestos. En los Sprints 2 y 4, se observa una alineación perfecta, lo que sugiere un enfoque metódico en la distribución y ejecución de tareas.

---

# 📝 Actas de Reunión

## 📅 Reunión 30/10/2024
- **Asistentes:** Grupo GC01, José Javier Berrocal Olmeda  
- **Temas tratados:**
  - 📆 Marco temporal de Jira (a actualizar a medida que avancen los sprints).
  - 👨‍🏫 Presentación del uso de Jira.

---

## 📅 Reunión 06/11/2024
- **Asistentes:** Grupo GC01, José Javier Berrocal Olmeda  
- **Temas tratados:**
  - ❓ Preguntas sobre el README añadido a la rama principal (main) del repositorio.
  - 📚 Nomenclatura de subtareas en Jira y Project Libre.
  - 📦 Formato de los repositorios secundarios para cada microservicio.
  - 📈 Migración de la planificación de Jira a Project Libre.
  - 🚀 Implementación de GitHub Actions lo antes posible.

---

## 📅 Reunión 13/11/2024
- **Asistentes:** Grupo GC01, José Javier Berrocal Olmeda  
- **Temas tratados:**
  - 📅 Revisión de la fecha de los commits de los proyectos.
  - 🗓️ Planificación de subtareas en JIRA.
  - 🔍 Discusión sobre subtareas de testing.
  - 🤝 Debate sobre si una misma historia de usuario puede dividirse en distintos microservicios.

---

# 📝 Notas Adicionales
- **:octocat: Workflow Commits Github:** En ciertos casos, cuando las subtareas a desarrollar dependen de un código ya implementado en la rama *develop*, se realiza primero un merge desde *develop* hacia la rama correspondiente. Esto permite incorporar los cambios existentes y trabajar sobre el código previamente desarrollado, evitando la duplicación innecesaria de programación.
