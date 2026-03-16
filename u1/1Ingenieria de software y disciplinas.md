¡Por supuesto! Aquí tienes un apunte de estudio completo y estructurado basado en el PowerPoint de la Unidad 1.1 "Ingeniería de Software y sus disciplinas". He organizado, detallado y ejemplificado los conceptos para que te sirva como una guía de estudio efectiva.

---

### Apunte de Estudio: Ingeniería de Software y sus Disciplinas

**Materia:** Ingeniería y Calidad de Software
**Fuente:** Presentación Unidad 1.1 - Esp. Ing. Mónica Colombo

---

### Tabla de Contenidos

1.  **Introducción y Motivación:** La Crisis del Software
2.  **Perspectiva Histórica:** Evolución del Software (Década 1950-2010)
3.  **Naturaleza y Problemas del Desarrollo de Software**
4.  **Los Mitos del Software**
    - Mitos de Gestión
    - Mitos del Cliente
    - Mitos del Desarrollador
5.  **Características Esenciales del Software**
6.  **Definición de Ingeniería de Software**
    - Ingeniería de Software como Tecnología Multicapa
7.  **Procesos de Ingeniería de Software**
    - Clasificación de los Procesos
8.  **Diferencias: Ing. en Sistemas vs. Ing. de Software vs. Ing. de Componentes**
9.  **Ciclos de Vida del Software (Modelos de Proceso)**
    - Conceptos Clave: Proceso, Metodología, Ciclo de Vida
    - Modelos de Proceso Genéricos
    - Criterios para la Elección de un Modelo
    - Características de los Productos de Software
10. **Ingeniería de Requisitos**
    - Problemas Comunes en la Captura de Requisitos
    - Leyes y Lemas Fundamentales
    - Conceptos: Requerimientos, Definición vs. Especificación
    - Tipos de Requisitos: Usuario (DRU) vs. Software (ERS) - Ejemplo Práctico
    - Requisitos No Funcionales
    - Validación y Gestión de Requisitos
11. **Métodos de Ingeniería de Software**
12. **Retos Actuales de la Ingeniería de Software**
13. **Usabilidad en el Desarrollo de Software**
    - Concepto y Dimensiones de la Usabilidad
    - Calidad en Interfaces de Usuario y Accesibilidad
14. **Introducción a la Guía SWEBOK**
    - Objetivos y Áreas de Conocimiento
15. **Bibliografía Recomendada**

---

### 1. Introducción y Motivación: La Crisis del Software

La Ingeniería de Software surge como disciplina científica para resolver dos problemas fundamentales que enfrentaban (y aún enfrentan) las organizaciones y profesionales:

- **Incapacidad para predecir** el tiempo, esfuerzo y costo necesarios para desarrollar un proyecto de software.
- La necesidad de abordar la **"crisis del software"** (1965-1985), un período caracterizado por la creciente demanda de sistemas complejos y la inmadurez de la industria para producirlos de manera controlada y con calidad.

### 2. Perspectiva Histórica: Evolución del Software (Década 1950-2010)

El software ha evolucionado drásticamente, pasando de ser un añadido del hardware a ser el elemento central de los negocios y la sociedad.

- **1950-60: "Software como un añadido"**
    - Aplicaciones sencillas.
    - Desarrollo artesanal y a medida.
    - Lenguajes de bajo nivel (ensamblador).
- **1960-70: "Software como producto"**
    - Primeras aplicaciones complejas.
    - Aparecen los lenguajes de alto nivel y compiladores.
    - **Surge la "Crisis del Software".**
- **1970-80: Programación Estructurada**
    - Nacen los primeros métodos estructurados y el modelado de datos (Modelo Relacional).
    - **Primeras etapas de la Ingeniería del Software.**
- **1980-90: Programación Orientada a Objetos (OO)**
    - Aparecen los SGDB, GUIs, y tecnologías Cliente/Servidor.
    - Primeros métodos OO y herramientas CASE (1ª generación).
- **1990-00: Popularización de Internet**
    - Generalización de la POO, programación visual, componentes (CORBA) y nuevas plataformas (Java, .NET).
    - **Fin de la "Guerra de los Métodos" con la llegada de UML (1997).**
    - Auge de los patrones de diseño.
- **2000-10: Comercio Electrónico y Web 2.0**
    - Desarrollo web, seguridad, arquitecturas orientadas a servicios (SOA).
    - **Aparecen los Métodos Ágiles.**
    - Desarrollo Global de Software (GSD) y open source.

**A pesar de los avances, los problemas persisten:** subexplotación del hardware, incapacidad para atender la demanda y para mantener el software existente.

### 3. Naturaleza y Problemas del Desarrollo de Software

La naturaleza lógica del software introduce desafíos únicos:

- **Se desarrolla, no se fabrica:** El costo principal está en el diseño y la ingeniería, no en la producción en serie. La calidad del diseño es fundamental.
- **No se "estropea" como el hardware:** No se desgasta por el uso, pero se **deteriora** con los cambios. Cada modificación puede introducir nuevos defectos. Si un componente falla, no se reemplaza, se rediseña.
- **Construcción a medida:** Históricamente, se ha basado poco en el ensamblaje de componentes reutilizables, aunque la reutilización es una meta clave.
- **La "crisis" se manifiesta en:**
    - Planificación y estimaciones imprecisas.
    - Baja productividad.
    - Dificultad para mantener el software existente.
    - Insatisfacción del cliente.

### 4. Los Mitos del Software

Son creencias erróneas y arraigadas que generan falsas expectativas y conducen al fracaso de los proyectos.

| Tipo de Mito | Mito | Realidad |
| :--- | :--- | :--- |
| **Mitos de Gestión** | "Si fallamos en la planificación, podemos añadir más programadores para recuperar el tiempo." | Añadir personal a un proyecto retrasado solo lo retrasa más. Los nuevos recursos necesitan tiempo de formación y comunicación (Ley de Brooks). |
| | "Mi gente tiene las herramientas más avanzadas, eso es suficiente." | Las herramientas son solo una parte. Se necesitan procesos definidos, métodos y personal capacitado. |
| **Mitos del Cliente** | "Los requisitos pueden cambiar continuamente porque el software es flexible." | El costo de un cambio crece exponencialmente cuanto más avanzado está el proyecto. Es mucho más barato cambiar un requisito en la fase de definición que en la de pruebas o mantenimiento. |
| **Mitos del Desarrollador** | "Una vez que el programa funciona, el trabajo ha terminado." | El 60-80% del esfuerzo total de un proyecto se invierte **después** de la primera entrega, en tareas de mantenimiento (corrección, adaptación, mejora). |
| | "Lo único que se entrega es el programa funcionando." | La **configuración del software** incluye mucho más: documentación (requisitos, diseño, manuales), planes de proyecto, modelos (DER, wireframes), código fuente y casos de prueba. |

### 5. Características Esenciales del Software

1.  **Desarrollo vs. Fabricación:** El software es un producto lógico. Su creación es un proceso de ingeniería, no de fabricación en cadena.
2.  **Deterioro por Cambios:** No se estropea por el paso del tiempo, sino que se vuelve menos confiable a medida que se modifica, porque cada cambio puede degradar su diseño original.
3.  **Construcción a Medida (y Reutilización):** Aunque tradicionalmente se construía desde cero, la ingeniería moderna busca activamente la reutilización de componentes, patrones y bibliotecas para mejorar la productividad y la calidad.

### 6. Definición de Ingeniería de Software

- **Definición:** Es una **disciplina de ingeniería** que comprende **todos los aspectos de la producción de software**, desde la especificación inicial hasta el mantenimiento del sistema, abarcando no solo el proceso técnico sino también la gestión de proyectos y el uso de herramientas y métodos.
- **Objetivo:** Producir software de calidad, de manera sistemática, controlada y predecible, dentro del tiempo y costo estimados.

#### Ingeniería de Software como Tecnología Multicapa (Pressman)

Pressman la visualiza como una tecnología de tres capas que se apoyan mutuamente:

1.  **Capa de Proceso (Fundamento):** Define el marco de trabajo que debe establecerse para que las técnicas y herramientas se apliquen de manera efectiva. Permite la gestión y el control del proyecto.
2.  **Capa de Métodos:** Indican **cómo** construir el software técnicamente. Incluyen análisis de requisitos, diseño, construcción de programas, pruebas y mantenimiento.
3.  **Capa de Herramientas:** Proporcionan un soporte automatizado o semiautomatizado para los procesos y los métodos (ej. herramientas CASE, IDEs, gestores de versiones).

### 7. Procesos de Ingeniería de Software

Los procesos de software se pueden clasificar en cinco categorías principales que cubren todas las actividades de una organización y un proyecto.

| Categoría                         | Descripción                                                                                                                                                                                                                                                    | Subprocesos Clave (Ejemplos)                                                                                                                                                                                                                                                         |
| :-------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Organizacionales**           | Agrupa procesos que están relacionados con la organización donde se elaboran los productos de software. Están vinculados con los objetivos de esta organización y se encargan de elaborar procesos, productos o activos que ayuden a alcanzar estos objetivos. | • *Alineación de los procesos con la organización.*<br>• *Establecimiento de procesos de software.*<br>• *Evaluación de procesos de software.*<br>• *Mejora de procesos de software.*<br>• *Gestión de recursos humanos.*<br>• *Gestión de la infraestructura.*<br>• *Reutilización* |
| **2. Transversales**              | Estos procesos se apoyan en la contratación, el desarrollo y la entrega del software al cliente y contribuyen a que su uso y operación sea correcto.                                                                                                           | Identificación de necesidades del cliente, contratos, entrega e instalación, soporte y medición de la satisfacción.                                                                                                                                                                  |
| **3. Gestión de Proyectos**       | Coordinan los recursos para cumplir con los objetivos del proyecto.                                                                                                                                                                                            | Planificación del ciclo de vida, elaboración del plan, organización del equipo, gestión de requisitos, calidad, riesgos y cronograma.                                                                                                                                                |
| **4. Desarrollo y Mantenimiento** | El corazón técnico del proyecto: construcción y evolución del sistema.                                                                                                                                                                                         | Desarrollo de requisitos, diseño, implementación, integración, pruebas y mantenimiento del software.                                                                                                                                                                                 |
| **5. Soporte**                    | Pueden ser utilizados por cualquier otro proceso a lo largo del ciclo de vida.                                                                                                                                                                                 | Desarrollo de documentación, gestión de la configuración, aseguramiento de la calidad, resolución de problemas y revisiones.                                                                                                                                                         |

### 8. Diferencias: Ing. en Sistemas vs. Ing. de Software vs. Ing. de Componentes

- **Ingeniería en Sistemas:** Se enfoca en el **sistema de información completo**, incluyendo hardware, software, personas, bases de datos y procesos de negocio. Se ocupa de la especificación, diseño, arquitectura, integración y gestión de la información de todo el sistema.
- **Ingeniería de Software:** Es una **parte** de la Ingeniería en Sistemas. Se centra exclusivamente en el **desarrollo del software**, desde los requisitos hasta el mantenimiento.
- **Ingeniería de Componentes:** Es una **metodología** dentro de la Ingeniería de Software que se basa en la creación y reutilización de componentes de software independientes y modulares para construir sistemas.

### 9. Ciclos de Vida del Software (Modelos de Proceso)

- **Proceso:** Conjunto ordenado de tareas que, usando recursos y bajo restricciones, transforma una entrada en una salida.
- **Proceso de Software:** Conjunto de actividades para transformar los requisitos del usuario en un sistema software.
- **Ciclo de Vida (Modelo de Proceso):** Es la estructura que organiza y da coherencia a las actividades del proceso de desarrollo. Define las fases, hitos y productos a obtener.
- **Metodología:** Es la combinación de un **ciclo de vida** con una colección de **métodos** que indican cómo llevar a cabo cada actividad.

#### Modelos de Proceso Genéricos

1.  **Cascada (Waterfall):** Secuencial y rígido. Las fases (Requisitos -> Diseño -> Implementación -> Prueba -> Mantenimiento) no se solapan. Bueno para proyectos con requisitos muy bien comprendidos y estables.
2.  **Desarrollo Evolutivo:** Se desarrolla una versión inicial, se muestra al cliente y se refina en base a su feedback. Ideal cuando los requisitos son incompletos.
    - *Exploratorio:* Se trabaja con el cliente para refinar los requisitos.
    - *Prototipado:* Se construyen prototipos (maquetas) para entender mejor los requisitos.
3.  **Desarrollo Incremental:** El sistema se construye y entrega por partes (incrementos). Cada incremento añade funcionalidad. El cliente obtiene valor rápidamente.
4.  **Espiral:** Combina la naturaleza iterativa del prototipado con los aspectos controlados y sistemáticos del modelo en cascada, con un fuerte énfasis en el **análisis de riesgos** en cada iteración.
5.  **Transformaciones Formales:** Se parte de una especificación matemática formal del sistema y se transforma paso a paso en un programa ejecutable. Utilizado en sistemas de seguridad crítica.
6.  **Basado en Componentes Reutilizables:** El sistema se ensambla integrando componentes ya existentes (ya sea de terceros o desarrollados internamente).

#### Criterios para la Elección de un Modelo de Proceso

La elección del modelo depende del proyecto y del producto. La siguiente tabla resume la idoneidad de cada modelo según diferentes criterios:

| Modelo de Proceso | Requisitos no predefinidos | Software Altamente Fiable | Gestión de Riesgos | Correcciones sobre la marcha | Visibilidad para el Cliente |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cascada** | Bajo | Alto | Bajo | Bajo | Bajo |
| **Evolutivo (Exploratorio)** | Medio/Alto | Medio/Alto | Medio | Medio/Alto | Medio/Alto |
| **Evolutivo (Prototipado)** | Alto | Medio | Medio | Alto | Alto |
| **Desarrollo Formal** | Bajo | Alto | Bajo/Medio | Bajo | Bajo |
| **Orientado a Reutilización** | Medio | Bajo/Alto | Bajo/Medio | Alto | Alto |
| **Incremental** | Bajo | Alto | Medio | Bajo | Bajo |
| **Espiral** | Alto | Alto | Alto | Medio | Medio |

- **Guía práctica:**
    - **Sistemas bien comprendidos:** Cascada.
    - **Sistemas de seguridad crítica con requisitos estables:** Modelos formales.
    - **Especificaciones incompletas:** Prototipado o evolutivo.
    - Se pueden usar **modelos híbridos** para diferentes partes de un mismo proyecto.

#### Características de los Productos de Software (Criterios de Calidad)

Un buen software debe ser:
- **Mantenible:** Fácil de modificar y evolucionar.
- **Confiable:** Que no cause daños en caso de fallo.
- **Eficiente:** Que no desperdicie recursos del sistema.
- **Utilizable (Usable):** Con una interfaz y documentación adecuadas.
- **Seguro:** Protege la información y el sistema.

### 10. Ingeniería de Requisitos

Es el proceso de descubrir, analizar, documentar y mantener los requisitos de un sistema.

#### Problemas Comunes
- Los usuarios no saben lo que quieren.
- Múltiples usuarios con visiones contradictorias.
- Incapacidad para detallar el conocimiento de forma precisa.

#### Leyes y Lemas (Que nos recuerdan la dificultad)
- **Ley de Ziv:** "Los requisitos nunca se entienden completamente".
- **Ley de Humphrey:** "Los usuarios no saben realmente el software que quieren hasta que lo ven funcionando".
- **Lema de Wegner:** "Un sistema interactivo nunca puede ser ni especificado ni testeado por completo".

#### Conceptos Clave
- **Requerimiento:** Capacidad que debe tener un sistema para solucionar un problema.
- **Definición de Requisitos (Documento de Requisitos de Usuario - DRU):** Declaración en lenguaje natural, con diagramas, de los servicios del sistema. Está escrito **para el cliente**. Es de alto nivel.
- **Especificación de Requisitos (Especificación de Requisitos de Software - ERS):** Documento estructurado y detallado que sirve como contrato y base para el diseño. Está escrito **para el equipo de desarrollo**.

#### Tipos de Requisitos

1.  **Requisitos de Usuario (DRU):** "El sistema debe permitir gestionar las ventas de la tienda."
2.  **Requisitos del Sistema / Software (ERS):** Desglosan el requisito de usuario en detalle técnico.
    - *Requisitos Funcionales:* Declaraciones de los servicios que debe proporcionar el sistema, cómo debe reaccionar a entradas particulares y cómo debe comportarse en situaciones específicas. (Ej: "El sistema calculará el IVA de cada línea de venta").
    - *Requisitos No Funcionales:* Restricciones sobre los servicios o funciones ofrecidos por el sistema. Incluyen restricciones de tiempo, del proceso de desarrollo, estándares, etc. A menudo son más críticos que los funcionales. (Ej: "El sistema debe procesar una venta en menos de 2 segundos", "El sistema debe estar disponible el 99.5% del tiempo").

#### Ejemplo Práctico: DRU vs. ERS

- **DRU (Requisito de Usuario):** «El software debe acceder a archivos externos creados por otras herramientas».

- **ERS (Especificación de Requisitos de Software):**
    1.1. El usuario debe poder elegir el tipo de archivo externo.
    1.2. Cada tipo de archivo externo se puede asociar con la herramienta que produce ese tipo de archivo.
    1.3. Cada tipo de archivo externo puede ser representado por un icono en la barra de herramientas.
    1.4. Este icono puede ser definido por el usuario.
    1.5. Cuando el usuario selecciona uno de estos iconos, el efecto es aplicar la herramienta asociada a ese tipo de archivo.

#### Validación de Requisitos
Técnicas para asegurar que los requisitos son correctos, completos y consistentes:
- **Revisiones de requisitos:** Un equipo revisa sistemáticamente el documento.
- **Construcción de prototipos:** Los usuarios interactúan con un modelo del sistema.
- **Generación de casos de prueba:** Si un requisito no se puede probar, está mal definido.
- **Análisis de consistencia automática:** Usando herramientas para modelos formales.

### 11. Métodos de Ingeniería de Software

- **Desarrollo Convencional (Sin Metodología):** Enfoque artesanal, no recomendado.
- **Desarrollo Estructurado:** Se centra en procesos o datos. Utiliza técnicas como diagramas de flujo de datos o diagramas entidad-relación.
- **Desarrollo Orientado a Objetos:** Se centra en objetos que combinan datos y comportamiento (UML es su lenguaje estándar).
- **Tradicionales vs. Ágiles:** Los métodos tradicionales (como Cascada) son más rígidos y planificados, mientras que los ágiles (como Scrum) son iterativos, flexibles y colaborativos.

### 12. Retos Actuales de la Ingeniería de Software

1.  **Hacer frente a los sistemas heredados (Legacy Systems):** Mantener y evolucionar sistemas viejos pero críticos para el negocio, que son costosos y arriesgados de modificar.
2.  **Hacer frente a la creciente diversidad:** Los sistemas deben ejecutarse en múltiples plataformas (web, móvil, cloud, IoT) y cumplir con diversas expectativas.
3.  **Hacer frente a las demandas de entrega con tiempos reducidos:** La presión del mercado exige ciclos de desarrollo cada vez más cortos, lo que obliga a usar métodos ágiles y reutilización.

### 13. Usabilidad en el Desarrollo de Software

- **Concepto:** La usabilidad es el grado en que un producto puede ser utilizado por usuarios específicos para alcanzar objetivos concretos con **efectividad, eficiencia y satisfacción** en un contexto de uso especificado.
- **Dimensiones Clave:**
    1.  **Aproximación al usuario:** Conocer y trabajar con los usuarios reales.
    2.  **Conocimiento del contexto de uso:** Entender el entorno y las tareas de los usuarios.
    3.  **Satisfacer las necesidades del usuario:** El producto debe ayudar al usuario a lograr sus metas.
    4.  **Los usuarios son los jueces:** Son ellos quienes determinan si un producto es fácil de usar, no los desarrolladores.
- **Beneficios de la Usabilidad:**
    - Reducción de costos de producción, mantenimiento y soporte.
    - Mejora de la calidad del producto.
- **Accesibilidad (Usabilidad Universal):** Diseñar para que el producto pueda ser utilizado por la mayor cantidad de personas posible, incluyendo aquellas con discapacidades. Los principios incluyen: uso equitativo, flexible, simple e intuitivo, información perceptible, tolerancia al error, mínimo esfuerzo físico y tamaño/espacio adecuado.

### 14. Introducción a la Guía SWEBOK

**(Software Engineering Body of Knowledge)**

- **Objetivo Principal:** Proporcionar una guía completa y consensuada del cuerpo de conocimiento de la Ingeniería de Software.
- **Fines Específicos:**
    1.  Identificar las partes del conocimiento con consenso universal.
    2.  Organizar estas partes en Áreas de Conocimiento (KAs).
    3.  Crear medios para acceder a ellas.
- **Áreas de Conocimiento (KA) de SWEBOK v3.0 (15 áreas):**
    1.  Requisitos de Software
    2.  Diseño de Software
    3.  Construcción de Software
    4.  Pruebas de Software
    5.  Mantenimiento de Software
    6.  Gestión de la Configuración del Software
    7.  Gestión de la Ingeniería de Software
    8.  Proceso de Ingeniería de Software
    9.  Modelos y Métodos de Ingeniería de Software
    10. Calidad de Software
    11. Práctica Profesional de la Ingeniería de Software
    12. Economía de la Ingeniería de Software
    13. Fundamentos de Computación
    14. Fundamentos Matemáticos
    15. Fundamentos de Ingeniería

- **Utilidad:** La guía SWEBOK es una referencia para profesionales (mejorar habilidades), educadores (diseñar currículos), organizaciones (definir procesos) e investigadores (identificar nuevas áreas de estudio).

### 15. Bibliografía Recomendada

1.  SOMMERVILLE, Ian. "Ingeniería de Software". 6ª/7ª/10ª Ed. Pearson/Addison Wesley.
    - *(Leer específicamente págs. 327-347 sobre usabilidad/diseño de interfaz de usuario).*
2.  PRESSMAN, Roger S. "Ingeniería del Software: Un Enfoque Práctico". 7ª Ed. McGraw-Hill.
    - *(Leer específicamente págs. 265-292 sobre principios de análisis y requisitos).*
3.  PIATTINI, Mario; GARZAS PARRA, Javier. "Fábricas de Software: Experiencias, Tecnologías y Organización". Alfaomega-Ra-Ma.
4.  PIATTINI, Mario; GARCIA, Felix. "Calidad en el Desarrollo y Mantenimiento del Software". Alfaomega-Ra-Ma.
5.  BRAUDE, Eric. "Ingeniería de Software, Una Perspectiva Orientada a Objetos". Alfaomega.
6.  SANCHEZ, Salvador; SICILIA, Miguel; RODRIGUEZ, Daniel. "Ingeniería del Software, Un Enfoque desde la Guía SWEBOK". Alfaomega.