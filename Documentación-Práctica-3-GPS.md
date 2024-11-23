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

## 9. 📊 Informes de JIRA

A continuación, se presenta el **Diagrama de Flujo Acumulado** generado en JIRA, el cual refleja el estado de las tareas en los distintos estados de avance ("Por hacer", "En curso", "Listo"). Este tipo de gráfico nos permite analizar cómo evolucionan las tareas a lo largo del tiempo y si existen cuellos de botella o acumulación en alguna etapa del flujo de trabajo.

### Diagrama de Flujo Acumulado:

![Diagrama de Flujo Acumulado](https://github.com/user-attachments/assets/7ed2d4bf-f7da-424b-83c8-c8d600d4b22a)

- **Leyenda**:
  - 🟪 **Por hacer**: Tareas que aún no han sido iniciadas.
  - 🟦 **En curso**: Tareas que están en desarrollo.
  - 🟩 **Listo**: Tareas que ya han sido completadas.

#### Análisis del Diagrama:
En la imagen, se puede observar que, a medida que avanzamos en el proyecto, las tareas que se encuentran en la etapa de **Por hacer** han aumentado progresivamente. Aún no hay tareas en los estados de "En curso" ni "Listo", lo que indica que, hasta el momento, el trabajo planificado no ha comenzado activamente. Este patrón es normal en las primeras fases del proyecto, donde se concentra la planificación y la asignación de tareas.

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
