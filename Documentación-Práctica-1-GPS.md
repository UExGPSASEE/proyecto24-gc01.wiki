
# 🏢 Definición de la Empresa de Desarrollo de Software

Nos centraremos en gestionar el proyecto desarrollado en la asignatura de **ASEE**, que tiene como objetivo la integración de varios microservicios de Netflix.

---

# 👥 Definición del Equipo de Trabajo

El equipo de trabajo está formado por:

- **Aaron Manzano Mateos**
- **David Gordillo Burrero**
- **Guillermo Bermejo Babiano**
- **Ángel Macías Barro**

*Asignación de roles próximamente.*

## 🚀 Roles en el Proceso de Desarrollo

- **Product Owner**:  
  Representa al cliente o usuario en el equipo. Define y prioriza las funcionalidades en el **Product Backlog** y asegura que el equipo trabaja en lo que genera mayor valor. En este proyecto, el profesorado de ASEE ocupará este rol.

- **Scrum Master**:  
  Coordina el equipo y el proceso Scrum. Elimina impedimentos y asegura que el equipo siga las prácticas de Scrum. En este caso, será un rol complementario al de Developer y será representativo.

- **Developer**:  
  Encargado de convertir los requerimientos del Product Backlog en incrementos funcionales de alta calidad. Colabora con el equipo para completar tareas durante los sprints.

---

# 📋 Modelo del Proceso de Desarrollo

Hemos decidido utilizar el modelo **Scrum** debido a que es ampliamente conocido por el equipo. Además, Scrum promueve la colaboración, adaptación continua y entrega incremental de valor, siendo ideal para gestionar proyectos complejos de manera ágil y eficiente.

---

# 🔄 Definición del Proceso de Desarrollo

1. **Asignación de roles**: Se definirán los roles de los miembros del equipo.
2. **Sprints**: Se trabajará con sprints de una semana de duración.
3. **Artefactos de Scrum**:
   - **Product Backlog**: Especificación de requisitos que incluyen las funcionalidades necesarias.
   - **Sprint Backlog**: Documento que recoge los avances de cada sprint.
   - **Incremento**: Producto desarrollado hasta el momento, con los avances realizados en el sprint actual.

4. **Reuniones**:
   - **Sprint Planning**: Planificación de las tareas para el próximo sprint.
   - **Sprint Review**: Revisión del incremento desarrollado, con retroalimentación del equipo.
   - **Sprint Retrospective**: Evaluación del sprint para identificar mejoras en el proceso.

---

# 💡 Definición de la Idea o Producto

El producto a desarrollar es un sistema de reproducción y gestión de contenidos audiovisuales (películas, series, documentales), basado en una arquitectura de microservicios y componentes.

---

# 📜 Definición de los Requisitos

## Requisitos Funcionales

1. **Reproducir contenido multimedia**  
   Actor: Usuario consumidor  
   El usuario debe poder reproducir películas, series o documentales en su dispositivo (móvil, tablet, TV, ordenador, etc.).

2. **Filtrar contenido por género**  
   Actor: Usuario consumidor  
   El usuario debe poder filtrar contenido según el género deseado (comedia, acción, terror, etc.).

3. **Buscar contenido por título, actores o directores**  
   Actor: Usuario consumidor  
   El usuario debe poder realizar búsquedas por título, actores o directores.

4. **Añadir contenido a "Favoritos" o "Ver más tarde"**  
   Actor: Usuario consumidor  
   El usuario debe poder marcar contenido y agregarlo a una lista personal para verlo más tarde.

5. **Crear y gestionar perfiles personalizados**  
   Actor: Usuario consumidor  
   El usuario debe poder crear diferentes perfiles dentro de una cuenta, con recomendaciones y listas personalizadas.

6. **Añadir nuevo contenido**  
   Actor: Gestor de contenidos  
   El gestor debe poder agregar nuevo contenido a la plataforma, con detalles como título, sinopsis, géneros, imágenes, etc.

7. **Editar información del contenido existente**  
   Actor: Gestor de contenidos  
   El gestor debe poder actualizar la información de contenido existente (descripciones, actores, portadas, etc.).

8. **Eliminar contenido obsoleto o no disponible**  
   Actor: Gestor de contenidos  
   El gestor debe poder eliminar contenido que ya no esté disponible en la plataforma.

9. **Gestionar reseñas y calificaciones de los usuarios**  
   Actor: Gestor de contenidos  
   El gestor debe poder moderar y eliminar reseñas inapropiadas.

10. **Visualizar reseñas de los usuarios**  
   Actor: Usuario consumidor  
   Los usuarios deben poder ver las reseñas y calificaciones de otros usuarios sobre el contenido.

## Requisitos No Funcionales

1. **Escalabilidad**  
   La plataforma debe manejar un creciente número de usuarios y contenido sin afectar el rendimiento.

2. **Disponibilidad**  
   El sistema debe garantizar un tiempo de actividad del 99.9%, minimizando tiempos de inactividad.

3. **Seguridad de los datos**  
   Se deben implementar medidas de seguridad para proteger la información personal y de pago de los usuarios.

4. **Rendimiento**  
   El contenido multimedia debe cargarse sin retrasos, optimizando la calidad de reproducción.

5. **Compatibilidad multiplataforma**  
   La plataforma debe funcionar en diversos dispositivos y sistemas operativos, asegurando una experiencia uniforme.

---

# 🔗 Relaciones entre Requisitos

### Dependencia

- (R5) Crear y gestionar perfiles personalizados depende de:
  - (R4) Añadir contenido a una lista de "Favoritos" o "Ver más tarde"
  - (R3) Buscar contenido por título, actores o directores
  - (R2) Filtrar contenido por género

- (R7) Editar información del contenido existente depende de:
  - (R6) Añadir nuevo contenido

- (R8) Eliminar contenido obsoleto o no disponible depende de:
  - (R6) Añadir nuevo contenido

- (R10) Visualizar reseñas de los usuarios depende de:
  - (R9) Gestionar reseñas y calificaciones de los usuarios

### Complementariedad

- (R2) Filtrar contenido por género complementa:
  - (R3) Buscar contenido por título, actores o directores

- (R9) Gestionar reseñas y calificaciones complementa:
  - (R10) Visualizar reseñas de los usuarios

- (R6) Añadir nuevo contenido complementa:
  - (R5) Crear y gestionar perfiles personalizados

### Secuencia

- (R6) Añadir nuevo contenido precede a:
  - (R7) Editar información del contenido existente
  - (R8) Eliminar contenido obsoleto o no disponible

- (R4) Añadir contenido a una lista de "Favoritos" precede a:
  - (R5) Crear y gestionar perfiles personalizados

- (R9) Gestionar reseñas precede a:
  - (R10) Visualizar reseñas de los usuarios

---

# 🔍 Granularidad de los Requisitos

Tras analizar los requisitos, identificamos los siguientes como **requisitos épicos**:

1. **Reproducir contenido multimedia (R1)**:  
   Incluye múltiples tareas como la reproducción en distintos dispositivos, manejo de diferentes calidades y compatibilidad con formatos de vídeo.

2. **Crear y gestionar perfiles personalizados (R5)**:  
   Implica gestionar diferentes perfiles en una cuenta, cada uno con sus propias preferencias, recomendaciones y listas.

3. **Añadir nuevo contenido (R6)**:  
   Abarca la gestión de derechos, clasificación por edad, sinopsis, metadatos y la integración del contenido en el sistema de recomendaciones.

Estos requisitos épicos deben subdividirse en tareas más pequeñas para su correcta implementación.
