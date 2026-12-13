![Mosaico Humano de la Empresa: fuerza laboral y brechas salariales 2000–2021](assets/portada.svg?v=2)

[![Tableau](https://img.shields.io/badge/Tableau-Story-2F5249?style=flat-square&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/noelia.soto/viz/ProyectoFinal_SotoNoelia/Historia1)
[![Estado](https://img.shields.io/badge/estado-terminado-1E2A27?style=flat-square)](#)
[![Portfolio](https://img.shields.io/badge/ver_en_el_portfolio-9DB4A4?style=flat-square)](https://soto-noelia.github.io/proyecto-tableau.html)

**Narrativa visual en Tableau Story sobre la fuerza laboral de una empresa: cuántas personas hay, cómo se distribuyen y cómo varía el salario anual entre 2000 y 2021.**

**→ [Ver la historia interactiva en Tableau Public](https://public.tableau.com/app/profile/noelia.soto/viz/ProyectoFinal_SotoNoelia/Historia1)**

---

## `01` Objetivo
Examinar cómo se distribuyen los empleados por país y ciudad, cómo varía el salario anual promedio y qué diversidad étnica y cultural hay en la empresa.

**Para quién:** líderes y gerentes de Recursos Humanos, ejecutivos y analistas interesados en la diversidad y la distribución geográfica de la fuerza laboral.

## `02` Los datos
- **Fuente:** base de ejemplo de Recursos Humanos de [The Spreadsheet Guru](https://www.thespreadsheetguru.com/).
- **Alcance:** 1.000 empleados, período 2000–2021.
- **Variables:** país, ciudad, unidad de negocio, departamento, género, etnia, edad y salario anual.

## `03` Qué hice
1. **Estructura de la historia:** portada, dos tableros y una lámina final con datos, usuarios, objetivo y conclusiones.
2. **Parámetros y campos calculados:** *Dimensiones* (cambia la dimensión de análisis), *Salario Bruto* e *Incremento por Premio %* para estimar el salario con premio, y *Mayor remuneración anual por departamento*.
3. **Filtros interactivos** por país, género y etnia para recorrer cada vista.

## `04` Hallazgos

| Indicador | Valor |
|---|---|
| Empleados en total | 1.000 |
| Mujeres / hombres | 518 / 482 |
| Por unidad de negocio | Manufacturing 269 · Speciality Products 265 · Corporate 237 · R&D 229 |
| Salario anual promedio | $113.217 |
| Departamento con mayor remuneración | IT |

| Tablero 1. Composición de la plantilla | Tablero 2. Salarios |
|---|---|
| <img src="assets/tablero-composicion.jpg" alt="Tablero 1: composición de la plantilla"> | <img src="assets/tablero-salarios.jpg" alt="Tablero 2: salarios"> |
| Total de empleados y distribución por edad, etnia, género y unidad de negocio. | Remuneración por departamento, comparación por género y promedio anual por país entre 2000 y 2021. |

**Conclusiones**

- Hay disparidades salariales entre países que justifican revisar acciones de equidad salarial.
- Algunas zonas concentran muchos empleados, lo que puede indicar oportunidades de expansión.
- La diversidad étnica y cultural varía según la ubicación, y eso puede influir en la cultura de cada equipo.

## `05` Estructura
```text
mosaico-humano-tableau/
├── dashboard/
│   └── mosaico-humano-de-la-empresa.twbx   libro de trabajo de Tableau (incluye los datos)
├── assets/
│   ├── portada.svg              portada del README
│   ├── tablero-composicion.jpg  captura del tablero 1
│   └── tablero-salarios.jpg     captura del tablero 2
└── README.md
```
Para abrir el `.twbx` se puede usar [Tableau Public Desktop](https://www.tableau.com/products/public/download), que es gratuito.

## `06` Herramientas
Tableau (Story, parámetros, filtros) · Excel

## `07` Por qué importa
Un tablero de RR. HH. no sirve si solo muestra cantidades: tiene que ayudar a ver dónde hay desigualdad. Armarlo como historia, con un orden de lectura claro, hace que el análisis lo pueda seguir alguien que no trabaja con datos.

---

<sub>**Noelia Soto** · Analista de Datos · Automatización · QA — [Portfolio](https://soto-noelia.github.io) · [LinkedIn](https://www.linkedin.com/in/noeliasoto/) · [GitHub](https://github.com/soto-noelia)</sub>
