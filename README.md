# LS (Latino Studio)

**Entorno de desarrollo integrado para el lenguaje de programación Latino.**

LS (Latino Studio) es un proyecto cuyo objetivo es desarrollar un entorno de desarrollo integrado (IDE) especializado en el lenguaje de programación [Latino](https://github.com/lenguaje-latino/latino).

Su propósito es proporcionar a los desarrolladores un espacio de trabajo completo desde el cual puedan crear, editar, ejecutar, organizar y depurar sus programas escritos en Latino.

El proyecto busca ofrecer una experiencia de desarrollo moderna, combinando características de entornos como Visual Studio Code, Sublime Text y Apache NetBeans.

> **Estado del proyecto:** En planificación y diseño. El desarrollo todavía no ha comenzado.

---

## ¿Qué es Latino Studio?

Latino Studio pretende convertirse en un entorno de desarrollo especializado en Latino, diseñado para facilitar tanto el aprendizaje del lenguaje como el desarrollo de aplicaciones más complejas.

No será únicamente un editor de texto con resaltado de sintaxis.

Se plantea como un IDE completo que reúna las herramientas necesarias para trabajar con proyectos Latino desde una misma aplicación.

La interfaz tendrá una identidad visual propia, con un diseño moderno, configurable y adaptable a las preferencias de cada desarrollador.

## Objetivos principales

- Crear un IDE especializado en Latino.
- Facilitar la escritura y edición de código.
- Incorporar herramientas de ejecución y depuración.
- Proporcionar un explorador de archivos y proyectos.
- Implementar autocompletado y sugerencias.
- Ofrecer una terminal integrada.
- Facilitar la instalación y administración de bibliotecas.
- Permitir personalizar la apariencia del entorno.
- Integrar progresivamente herramientas para desarrollar interfaces gráficas.
- Utilizar Latino UI para construir la interfaz del propio IDE en una futura etapa.

## Características previstas

### 1. Editor de código

El editor será uno de los componentes principales de Latino Studio.

Se contemplan las siguientes funcionalidades:

- Resaltado de sintaxis para Latino.
- Numeración de líneas.
- Identificación de errores.
- Autocompletado.
- Sugerencias de código.
- Pestañas para múltiples archivos.
- Búsqueda y reemplazo.
- Atajos de teclado.
- Indentación automática.
- Configuración de fuentes y tamaños.
- Edición de múltiples archivos simultáneamente.

Se evaluará la utilización de Monaco Editor como base del editor de código.

### 2. Explorador de archivos

Permitirá administrar los archivos y directorios de cada proyecto.

Funciones previstas:

- Visualización de carpetas.
- Creación de archivos y directorios.
- Renombrado.
- Eliminación.
- Apertura de archivos.
- Organización de proyectos.
- Acceso rápido a archivos recientes.

### 3. Ejecución de programas

Latino Studio permitirá ejecutar programas utilizando el intérprete de Latino.

Se pretende incorporar:

- Ejecución del archivo actual.
- Ejecución de proyectos.
- Consola de resultados.
- Visualización de errores.
- Acceso a los argumentos de ejecución.
- Gestión de procesos.

La integración se realizará respetando las capacidades reales del intérprete Latino.

### 4. Terminal integrada

El IDE incorporará una terminal desde la cual se podrán ejecutar comandos y herramientas.

Se estudiará la integración de tecnologías como xterm.js y los mecanismos necesarios para comunicarse con procesos del sistema operativo.

### 5. Autocompletado y análisis del código

Se pretende ofrecer asistencia durante la escritura del código.

Entre las funcionalidades previstas se encuentran:

- Sugerencias de funciones.
- Identificación de variables.
- Información sobre parámetros.
- Detección de errores.
- Advertencias.
- Navegación entre definiciones.
- Ayuda contextual.

Su implementación dependerá de las capacidades de análisis que podamos desarrollar alrededor del lenguaje Latino.

### 6. Depuración

Se estudiará la posibilidad de incorporar un depurador que permita:

- Ejecutar programas paso a paso.
- Establecer puntos de interrupción.
- Inspeccionar variables.
- Observar el flujo de ejecución.
- Identificar errores durante la ejecución.

Para conseguirlo será necesario investigar los mecanismos internos del intérprete y desarrollar una integración adecuada.

### 7. Temas y personalización

Latino Studio ofrecerá diferentes opciones visuales.

Se contemplan:

- Tema oscuro.
- Tema claro.
- Temas personalizados.
- Colores configurables.
- Fuentes y tamaños ajustables.
- Distribución configurable de paneles.
- Atajos de teclado personalizables.

El objetivo es permitir que cada desarrollador configure el entorno según sus preferencias.

### 8. Administración de proyectos

Se pretende facilitar la creación y organización de proyectos Latino.

Funciones previstas:

- Crear proyectos.
- Abrir proyectos existentes.
- Plantillas.
- Organización de archivos.
- Configuración del proyecto.
- Administración de dependencias.
- Acceso a ejemplos.

### 9. Diseñador visual

En una etapa posterior se contempla incorporar un diseñador visual para desarrollar interfaces gráficas utilizando Latino UI.

Permitirá trabajar visualmente con componentes como:

- Ventanas.
- Paneles.
- Botones.
- Entradas de texto.
- Etiquetas.
- Imágenes.
- Menús.
- Contenedores.

Se pretende ofrecer la posibilidad de arrastrar componentes, modificar sus propiedades y generar código Latino UI.

El diseñador contemplará tanto aplicaciones Web como Desktop.

## Tecnologías previstas

La arquitectura inicial de Latino Studio estará basada en tecnologías del ecosistema de aplicaciones de escritorio y desarrollo Web.

### Tecnologías principales

- **Electron:** base para construir la aplicación de escritorio.
- **TypeScript:** lenguaje principal para la lógica del IDE.
- **Monaco Editor:** editor de código.
- **HTML y CSS:** construcción de la interfaz.
- **Node.js:** comunicación con el sistema operativo y ejecución de procesos.
- **xterm.js:** posible base para la terminal integrada.
- **Electron Forge:** herramienta candidata para empaquetar y distribuir la aplicación.

Estas tecnologías son propuestas iniciales y podrán modificarse durante la investigación y el desarrollo.

## Relación con Latino UI

Latino Studio y Latino UI serán proyectos independientes.

Sin embargo, estarán diseñados para integrarse y aprovechar sus funcionalidades conjuntamente.

La intención es que Latino Studio utilice Latino UI para construir su propia interfaz gráfica a partir de la versión 3.0 de esta última.

Esta integración permitirá:

- Utilizar los componentes de Latino UI dentro del IDE.
- Probar la biblioteca en una aplicación real.
- Identificar limitaciones.
- Mejorar los componentes y motores.
- Facilitar el desarrollo de aplicaciones gráficas desde el propio IDE.

Durante las primeras versiones de Latino Studio, se utilizarán las tecnologías propias del IDE para construir su interfaz, sin depender prematuramente de Latino UI.

## Plan de desarrollo

### Latino Studio 1.0 — Entorno inicial

- Creación de la aplicación de escritorio.
- Editor de código.
- Resaltado de sintaxis Latino.
- Explorador de archivos.
- Apertura y edición de archivos `.lat`.
- Ejecución de programas.
- Consola integrada.
- Temas claro y oscuro.
- Configuración básica.

### Latino Studio 2.0 — Herramientas de desarrollo

- Autocompletado.
- Sugerencias de código.
- Análisis del código.
- Diagnóstico de errores.
- Mejoras de la terminal.
- Administración de proyectos.
- Administración de módulos y bibliotecas.
- Depuración, si el intérprete lo permite.
- Mejoras de productividad.

### Latino Studio 3.0 — Integración gráfica

- Integración avanzada con Latino UI.
- Diseñador visual de interfaces.
- Creación de aplicaciones Web.
- Creación de aplicaciones Desktop.
- Edición visual de componentes.
- Generación y edición de código.
- Vista previa de interfaces.
- Herramientas adicionales para el desarrollo gráfico.

Las versiones y funcionalidades son una planificación inicial que podrá ajustarse según los resultados del desarrollo.

## Instalación y distribución

Se pretende ofrecer Latino Studio mediante un instalador para Windows en sus primeras versiones.

El instalador incluirá los componentes y dependencias necesarios para comenzar a desarrollar en Latino.

Se contempla incluir:

- Latino Studio.
- Intérprete de Latino.
- Latino UI, cuando corresponda.
- Dependencias necesarias.
- Herramientas de ejecución.
- Plantillas y ejemplos iniciales.

El objetivo es evitar que los usuarios tengan que instalar y configurar manualmente cada componente.

La compatibilidad con Linux y macOS se estudiará para futuras versiones.

## Principios del proyecto

1. **Especialización:** Latino Studio estará diseñado alrededor del lenguaje Latino.
2. **Facilidad de uso:** las herramientas deberán ser accesibles para principiantes y desarrolladores experimentados.
3. **Productividad:** se buscará reducir las tareas repetitivas.
4. **Personalización:** cada usuario podrá adaptar el entorno a sus preferencias.
5. **Modularidad:** las funcionalidades estarán organizadas en módulos independientes.
6. **Integración:** se buscará una integración sólida con el ecosistema Latino.
7. **Estabilidad:** se priorizarán las pruebas y la calidad del software.
8. **Documentación:** se proporcionarán guías y ejemplos en español.

## Distribución y comunidad

Latino Studio pretende desarrollarse como un proyecto comunitario y ofrecerse gratuitamente.

Se contempla publicar su código fuente y permitir contribuciones de otros desarrolladores.

Las condiciones definitivas de licencia, modificación, redistribución y utilización comercial están pendientes de definición.

Inicialmente, el proyecto se desarrollará de manera independiente, con la intención de presentar sus resultados a Latino Org cuando exista una versión suficientemente funcional y demostrable.

## Estado actual

Latino Studio se encuentra en una etapa inicial de planificación.

Antes de comenzar su implementación se investigarán las capacidades del intérprete Latino, los mecanismos de ejecución, la integración con herramientas externas y las tecnologías necesarias para construir el IDE.

Todavía no existe una versión funcional del entorno de desarrollo.

## Proyecto relacionado

- **LU (Latino UI):** biblioteca independiente de interfaces gráficas para el lenguaje Latino.

---

**LS (Latino Studio)**  
*Un entorno de desarrollo para el lenguaje Latino.*
