# Programación Orientada a Objetos (POOB)

Agrupa las actividades académicas del curso: laboratorios, el parcial del primer tercio, un recurso y los dos proyectos.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Sobre la materia

**Programación Orientada a Objetos (POOB)**  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas · Escuela Colombiana de Ingeniería Julio Garavito

**Profesores:** SANTIAGO ROCHA DURÁN y MARÍA IRMA DÍAZ ROZO  
**Mantenido por:** [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)

## Información académica

**Unidad académica:** Decanatura de Ingeniería de Sistemas (ISIS)  
**Centro de estudios:** Ingeniería de Software  
**Universidad:** Escuela Colombiana de Ingeniería Julio Garavito  

## Estructura del proyecto

```
📦 Programacion-Orientada-a-Objetos
 ┣ 📂 Laboratorios/                                   # Laboratorios del curso, en orden
 ┃ ┣ 🔗 Formas-Geometricas-y-Torre-de-Hanoi-POOB        # Laboratorio 1: clases y objetos con el proyecto shapes
 ┃ ┣ 🔗 Calculadora-Relacional-Diseno-y-Pruebas-POOB    # Laboratorio 2: diseño y pruebas de la calculadora relacional
 ┃ ┣ 🔗 Automata-Celular-Herencia-e-Interfaces-POOB     # Laboratorio 3: herencia e interfaces en el autómata replicate
 ┃ ┣ 🔗 Excepciones-Tienda-de-Disfraces-POOB            # Laboratorio 4: excepciones en la tienda de disfraces
 ┃ ┣ 🔗 Interfaz-Grafica-Clustering-POOB                # Laboratorio 5: interfaz gráfica en Swing del juego Clustering
 ┃ ┗ 🔗 Persistencia-Replicate-POOB                     # Laboratorio 6: persistencia en replicate
 ┣ 📂 Parciales/                                      # Parciales
 ┃ ┗ 🔗 ECISanitas-POOB                                 # Parcial del primer tercio: modelo de clases de ECISanitas
 ┣ 📂 Recursos/                                       # Material de clase
 ┃ ┗ 🔗 Ecitroniks-Preparcial-POOB                      # Recurso: preparcial del primer tercio
 ┣ 📂 Proyectos/                                      # Proyectos del curso
 ┃ ┣ 🔗 TILTING-TILES-POOB                              # Proyecto inicial: rompecabezas de fichas que se inclinan
 ┃ ┗ 🔗 POOBvsZOMBIES-POOB                              # Proyecto final: juego de plantas contra zombis
 ┣ ⚙️ .gitmodules                                      # Rutas y URL de los submódulos
 ┗ 📄 README.md                                       # Este archivo
```

## Temas del curso

El curso va de los conceptos de clases y objetos a aplicaciones completas con interfaz gráfica y persistencia:

- Clases y objetos en Java, encapsulamiento, ocultación de información y sobrecarga.
- Relaciones entre objetos: asociación, multiplicidad, agregación y composición.
- Herencia, polimorfismo y clases abstractas.
- Interfaces y su diferencia con las clases abstractas.
- Excepciones: chequeadas y no chequeadas, propagación y excepciones propias.
- Interfaces gráficas con Swing y el patrón Modelo-Vista-Controlador.
- Colecciones y genéricos.
- Persistencia: serialización y archivos de texto.
- Del diagrama de clases al código, con pruebas de unidad y de aceptación.
- Prácticas de XP: diseño simple, refactorización y propiedad colectiva del código.

## Cosas a tener en cuenta

- Cada laboratorio parte de un proyecto base de BlueJ; el 3 y el 6 trabajan sobre el mismo autómata, `replicate`.
- El laboratorio 2 conserva solo el enunciado: su código no llegó a subirse.
- El preparcial Ecitroniks es material de clase de autor sin identificar, no una entrega propia.
- Los proyectos se hicieron en equipo y se entregaron por ciclos.

## Herramientas

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="60" alt="Logo de Java" title="Java" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/junit/junit-original.svg" width="60" alt="Logo de JUnit" title="JUnit" />&nbsp;&nbsp;
  <img src="https://upload.wikimedia.org/wikipedia/commons/5/5d/Duke_%28Java_mascot%29_waving.svg" width="60" alt="Duke, la mascota de Java, por Swing" title="Swing" />&nbsp;&nbsp;
  <img src="https://www.bluej.org/bluej-icon-256-2x.png" width="60" alt="Logo de BlueJ" title="BlueJ" />&nbsp;&nbsp;
  <img src="https://astah.net/wp-content/themes/AstahWP/assets/favicon/apple-touch-icon.png" width="60" alt="Logo de Astah" title="Astah" />
</p>

- **Java y [BlueJ](https://www.bluej.org/):** todos los laboratorios, el parcial y los proyectos; desde el laboratorio 3, también la compilación y la documentación desde la consola.
- **JUnit:** las pruebas de los laboratorios y de POOBvsZOMBIES.
- **Swing:** las interfaces gráficas del laboratorio 5 en adelante y de POOBvsZOMBIES.
- **[Astah](https://astah.net/):** los diagramas de clases del parcial y de los proyectos.

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

> [!TIP]
> En GitHub, al entrar a la carpeta de una actividad se abre su repositorio, con su propio README.

## Acceso y aportes

Si quieres ver las actividades o contribuir, [abre un issue](https://github.com/JuanGuayazanC/Programacion-Orientada-a-Objetos/issues/new) en este repositorio.

Explora, estudia y colabora. 🌱
