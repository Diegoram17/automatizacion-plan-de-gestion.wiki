# Sobre el Proyecto

Las organizaciones con varias unidades necesitan que cada una elabore su propio plan de gestión, alineado con los objetivos de la organización. Es el caso de una franquicia con sus locales, una empresa con sus sucursales o una universidad con sus facultades. Hoy este trabajo suele hacerse en hojas de cálculo y documentos sueltos, sin trazabilidad entre el diagnóstico, las estrategias y las metas.

La aplicación web guía ese proceso en un taller de 6 pasos:

1. **Análisis FODA:** elegir las fortalezas, debilidades, oportunidades y amenazas que describen a la unidad.
2. **Cruce y estrategias:** elegir las estrategias que resultan del cruce de los factores elegidos (FO, FA, DO y DA).
3. **Objetivos:** elegir una redacción de objetivo de la unidad por cada objetivo de la organización al que contribuyen las estrategias.
4. **Indicadores y metas:** dejar 1 o 2 indicadores por estrategia, con tipo, línea base, meta por año y responsable.
5. **Iniciativas:** dejar al menos una iniciativa por indicador, con responsable y años de ejecución.
6. **Cuadro de mando integral:** revisar el plan consolidado y exportarlo a Excel.

Cada elemento sugerido se puede editar, y el usuario puede agregar los suyos. El avance se guarda de forma automática.

Los usuarios se registran con correo y contraseña, y cada uno solo puede ver y editar sus propios planes. Un botón **Probar demo** permite recorrer un plan de ejemplo sin registrarse. El ejemplo corresponde a un local de una franquicia de pollerías ficticia.

# Modelo Conceptual

## Diagrama

```mermaid
classDiagram
  direction LR
  class User {
    email
    name
  }
  class Plan {
    name
    period
    generalObjective
    version
  }
  class StrategicObjective {
    code
    description
    perspective
  }
  class Factor {
    type
    description
    selected
  }
  class Strategy {
    description
    quadrants
    selected
  }
  class Objective {
    description
    selected
  }
  class Indicator {
    name
    formula
    unit
    type
    baseline
    targets
    selected
  }
  class Initiative {
    name
    years
    selected
  }
  class ResponsibleUnit {
    name
  }
  User "1" --> "*" Plan : elabora
  Plan "1" *-- "*" Factor
  Plan "1" *-- "*" Strategy
  Plan "1" *-- "*" Objective
  Plan "1" *-- "*" Indicator
  Plan "1" *-- "*" Initiative
  Strategy "*" --> "2..*" Factor : cruza
  Strategy "*" --> "1" StrategicObjective : contribuye a
  Objective "*" --> "1" StrategicObjective : concreta
  Indicator "*" --> "1" Strategy : mide
  Initiative "*" --> "1" Indicator : permite alcanzar
  Indicator "*" --> "0..1" ResponsibleUnit : responsable
  Initiative "*" --> "0..1" ResponsibleUnit : responsable
```

## Conceptos

| Concepto           | Descripción                                                                                       |
| ------------------ | ------------------------------------------------------------------------------------------------- |
| User               | Persona registrada que elabora planes de gestión                                                  |
| Plan               | Plan de gestión de una unidad para un periodo (por ejemplo, 2027-2029)                            |
| StrategicObjective | Objetivo estratégico de la organización, clasificado en una perspectiva del cuadro de mando       |
| Factor             | Fortaleza (F), debilidad (D), oportunidad (O) o amenaza (A) de la unidad                          |
| Strategy           | Estrategia que resulta del cruce de factores internos y externos, y contribuye a un objetivo de la organización |
| Objective          | Objetivo de la unidad, redactado para concretar un objetivo de la organización                    |
| Indicator          | Indicador que mide una estrategia, con línea base y meta por año                                  |
| Initiative         | Iniciativa que permite alcanzar las metas de un indicador, con sus años de ejecución              |
| ResponsibleUnit    | Área o cargo responsable de un indicador o de una iniciativa                                      |

Las perspectivas del cuadro de mando son Resultados, Grupos de interés, Procesos internos y Financiera y recursos.

# API REST

El API REST se desarrolla dentro del mismo repositorio. Las herramientas en las cuales está construido son las siguientes:

| Elemento                 | Herramienta                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------- |
| Base de datos            | Postgres (Neon)                                                                               |
| Framework                | Nest.js                                                                                       |
| ORM                      | Prisma                                                                                        |
| Lenguaje de programación | Typescript                                                                                    |
| Autenticación            | JWT                                                                                           |
| Repositorio              | [Diegoram17/automatizacion-plan-de-gestion](https://github.com/Diegoram17/automatizacion-plan-de-gestion) (carpeta `backend/`) |

# Front

El front será desarrollado usando el framework Angular, con componentes standalone y signals. El lenguaje de programación será Typescript. Los estilos se escriben en SCSS, sin librerías de componentes. La exportación a Excel se genera en el navegador, sin librerías externas.

# Despliegue

El front se publica en Vercel, el API en Render y la base de datos en Neon. GitHub Actions ejecuta las pruebas y el build en cada cambio, y el despliegue se hace al integrar en `main`.
