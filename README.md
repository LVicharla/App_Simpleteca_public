<p align="center">
  <img src="docs/img/logo.jpg" alt="Simpleteca" width="320">
</p>

<p align="center">
  <b>Tu día, en un solo sitio.</b><br>
  App personal para organizar tareas, ocio, alimentación, diario, proyectos y finanzas.
</p>

<p align="center">
  <img alt="PWA" src="https://img.shields.io/badge/app-PWA-000000">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-sin%20framework-000000">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-PostgreSQL-00bf63">
  <img alt="Vercel" src="https://img.shields.io/badge/deploy-Vercel-000000">
</p>

<details open>
<summary><b>Vista previa: recorrido por todas las categorías</b></summary>
<p align="center">
  <a href="https://github.com/user-attachments/assets/a8cca0b3-62cb-418d-8dbf-6d91c0aaa34d"><img src="docs/gif/categorias.gif" alt="Recorrido por las categorías de Simpleteca" width="300"></a><br>
  <sub>▶ Pulsa la animación para ver el vídeo completo, con notas</sub>
</p>
</details>

---

## Resumen

Simpleteca es una aplicación hecha a medida de mis necesidades personales. Nace de tener la vida repartida entre muchas apps distintas: una para las tareas, otra para los libros, otra para la lista de la compra, otra para los gastos, un cuaderno para el diario… Aquí está todo junto, conectado y con el mismo diseño.

- **Pensada para el día a día:** se instala en el móvil y la pantalla de inicio resume lo que toca hoy en todas las áreas.
- **Todo conectado:** las tareas, los objetivos y los avisos cruzan categorías. Por ejemplo, la lista de la compra se calcula con el menú y la despensa, y el objetivo de ahorro se cuenta con los movimientos de Finanzas.
- **Datos que se rellenan solos:** busca libros, películas, series y música en catálogos abiertos, y los alimentos por su código de barras.
- **Privada por diseño:** acceso solo por invitación y cada persona ve únicamente sus datos.

---

## Mi papel

Es un proyecto personal que he hecho de principio a fin, **con ayuda de herramientas de IA** para programar.

- **Idea y producto:** qué necesitaba resolver, qué categorías tiene la app y cómo se conectan entre sí.
- **Diseño visual y funcional:** identidad, colores, tipografías y pantallas, pensadas primero para el móvil.
- **Arquitectura y datos:** elegí Supabase (PostgreSQL) para aprender bases de datos. Diseñé el modelo de datos, la seguridad por usuario (Row Level Security) y más de 60 scripts SQL que construyen la base paso a paso.
- **Lógica financiera:** ratios de salud financiera, balance, budget, amortización de préstamos e inflación personal.
- **Pruebas:** los scripts se prueban en una base de pruebas antes de aplicarlos, y las pantallas se revisan con datos de demostración.

**Mi base previa**

- **Python básico:** hice un curso que me dio la base de programación para entender cómo se obtienen datos de fuentes externas, como las APIs de libros, series o datos oficiales que usa la app.
- **Arquitectura y modelado de datos:** a lo largo de mi trayectoria profesional y personal me he formado en Power BI y PostgreSQL. Esa base me ayudó a decidir cómo organizar la información de la app: qué tablas necesitaba, cómo se relacionan y dónde hacer cada cálculo.

> Este es un repositorio de presentación. El código está en un repositorio privado, disponible bajo petición.

---

## Qué hace

| Categoría | En una línea |
|---|---|
| **Inicio** | Las tareas de hoy, los avisos de todas las categorías y acceso rápido a cada una. |
| **Tareas** | Agenda y calendario con estado (pendiente, en curso, completada) y fechas límite. |
| **Mediateca** | Libros, películas, series, juegos y música con estado, puntuación y comentarios. Al añadir un título, lo busca en catálogos abiertos y trae portada, autor y año. |
| **Ocio** | Viajes y restaurantes visitados, con ubicación, precio y puntuación. |
| **Alimentación** | Menú semanal, lista de la compra calculada con la despensa, recetas y alimentos con nutrientes (escaneando el código de barras). |
| **Diario** | Ánimo, deporte, planes, ciclo y rutina de cada día, páginas con formato y objetivos. |
| **Formación & Proyectos** | Proyectos y formaciones con plazos, tareas, subtareas y notas. |
| **Finanzas** | Salud financiera, movimientos, balance, budget, préstamos y contexto macro. |
| **Sociedad** | Indicadores oficiales (INE, Eurostat, Banco Mundial, FMI) comparando España con otras regiones. |
| **Hogar, Mascotas y Otros** | Listas de tareas del día a día. |

Cada categoría puede tener **objetivos** («Leer 2 libros al mes», «Hacer deporte 4 veces por semana») que se cuentan solos con lo que vas apuntando.

---

## Funcionalidades por categoría

### 🏠 Inicio
- Tarjeta **Hoy** con las tareas del día y su estado.
- **Avisos** de todas las categorías: tareas vencidas, productos agotados en la despensa, gastos fijos por confirmar…
- Acceso a cada categoría, con el orden y las categorías visibles a tu gusto, iguales en todos tus dispositivos.

### ✅ Tareas
- **Agenda** (vencidas, hoy, próximas, sin fecha), **Calendario** del mes y tareas **sin planificar**.
- Estado de cada tarea en tres colores: pendiente, en curso y completada.
- Contadores de hechas, pendientes, en curso y vencidas.
- Filtros por categoría: desde cualquier categoría se abre su lista de tareas ya filtrada.

### 📚 Mediateca
- Pestañas de **Libros, Películas, Series, Juegos y Audio**.
- Al añadir un título lo busca en catálogos abiertos y trae portada, autor y año.
- Estado, puntuación del 0 al 10, fechas de inicio y fin, y comentarios. Cada pestaña muestra solo los campos que tienen sentido (por ejemplo, «Fecha vista» en películas).
- Buscador, filtros por estado, año y mes, y total de completados.
- Objetivos como «Leer 2 libros al mes» que se cuentan solos.

### ✈️ Ocio
- **Hostelería:** restaurantes, bares y cafeterías con zona, tipo, fecha de la visita, precio por persona, enlace a Google Maps, puntuación y comentarios.
- **Viajes:** país, ciudad, año, presupuesto y gasto, puntuación y comentarios.
- Filtros por estado, precio y ubicación.

### 🥗 Alimentación



https://github.com/user-attachments/assets/450f7a57-ebb6-429f-9090-67fdd908258a


- **Menú semanal** por momentos del día, con recetas o alimentos sueltos y raciones según cuántos sois en casa.
- **Lista de la compra** calculada con el menú menos lo que hay en la despensa, con sugerencias que aceptas o descartas y opción de compartir.
- **Despensa** con nivel de cada alimento (hay, poco, agotado), cantidad, ubicación y caducidad. Lo comprado se suma y lo cocinado se resta solo.
- **★ Siempre en casa:** los básicos que se acaban entran solos en la lista.
- **Recetas** con ingredientes, raciones, coste y favoritas, e ideas de menú con lo que ya tienes.
- **Catálogo** de alimentos con precios e histórico, medidas caseras y nutrientes, que se rellenan **escaneando el código de barras**.
- **Macros:** reparto de lo comido por grupos de alimentos.

### 📔 Diario
Bienestar y hábitos, día a día.

<details>
<summary><b>Vista previa: recorrido por el Diario</b></summary>
<p align="center">
  <a href="https://github.com/user-attachments/assets/7739d13e-33bd-4e67-8f58-2c094b9497a5"><img src="docs/gif/diario.gif" alt="Recorrido por el Diario" width="300"></a><br>
  <sub>▶ Pulsa la animación para ver el recorrido completo, con notas</sub>
</p>
</details>

- **Semana y mes:** ánimo, deporte, planes, ciclo y rutina de cada día de un vistazo.
- **Apuntar el día:** ánimo del 1 al 5 con emociones, deporte con minutos y estado (planificado, hecho o saltado), planes del día y cuidado personal.
- **Páginas del diario:** editor propio con títulos, resaltados, listas y casillas, con buscador.
- **Objetivos:** se cuentan solos, por ejemplo «Hacer deporte 4 veces por semana».

### 🎓 Formación & Proyectos
- Pestañas de **Proyectos** y **Formación**, con tipo, estado y año.
- Fechas de inicio y límite, barra de avance y aviso de **fuera de plazo**.
- Tareas y subtareas con hora, en cronología semanal y en la agenda del día.
- **Cuaderno de notas** por proyecto, con colores, notas fijadas, listas y casillas.
- **Hábitos del proyecto** («30 min de inglés al día») y notas de cómo ha ido cada día.

### 💶 Finanzas
Finanzas personales con criterio profesional: no solo registra gastos, sino que los analiza.

<details>
<summary><b>Vista previa: recorrido por Finanzas</b></summary>
<p align="center">
  <a href="https://github.com/user-attachments/assets/ed204b1a-1ca6-4f32-825e-9351c5197668"><img src="docs/gif/finanzas.gif" alt="Recorrido por Finanzas" width="300"></a><br>
  <sub>▶ Pulsa la animación para ver el recorrido completo, con notas</sub>
</p>
</details>

- **Resumen:** patrimonio neto, disponible y deudas, con cuatro ratios y su zona saludable: meses de cobertura, liquidez inmediata, endeudamiento y rentabilidad frente a la inflación.
- **Tasa de ahorro y margen discrecional** por el periodo que elijas, con gráficos de ingresos, gastos, ahorro y patrimonio.
- **Movimientos:** ingresos y gastos por categoría, fijos o variables. Importación de extractos bancarios y exportación a CSV.
- **Balance:** activo y pasivo, corriente y no corriente, y evolución del patrimonio.
- **Budget:** presupuesto mensual y anual, gastos puntuales y desviaciones frente a lo real.
- **Préstamos:** cuadro de amortización (sistema francés) y simulador para amortizar o cambiar cuota o plazo.
- **Contexto:** tu inflación personal con el IPC por grupos del INE, Euríbor y tipos del BCE.
- **Privacidad:** sin conexión bancaria ni claves, candado con huella o PIN y cifras ocultables.

### 🌍 Sociedad
- Cómo va la sociedad **solo con datos oficiales** (INE, Eurostat, Banco Mundial, FMI y BCE). Si falta un dato, lo dice: nunca lo estima.
- Satisfacción con la vida y bloques de Economía, Finanzas de los hogares, Impuestos, Social, Política, Medio ambiente, Redes sociales e IA.
- España comparada con la UE, EEUU, China, el mundo y Galicia, con previsiones solo de organismos oficiales.
- **Noticiero diario** con los titulares de varios periódicos, agrupados por tema.
- Los datos se actualizan solos cada día.

### 🏡 Hogar, Mascotas y Otros
- Categorías para los asuntos del día a día, cada una con su lista de tareas, sus avisos y su resumen.
- Además de las del sistema, se pueden crear categorías propias, como Mascotas.

### 🎯 Objetivos (en todas las categorías)
- Meta, unidad y periodo (día, semana, mes o año): «Ahorrar 300 € al mes», «Comer legumbres 3 veces por semana».
- Se cuentan solos con lo que apuntas en cada categoría, o a mano con un toque.

---

## Privacidad

- Cada usuario ve solo sus datos (Row Level Security en la base de datos).
- Acceso solo por invitación.
- Finanzas sin conexión bancaria: la base de datos rechaza IBAN, tarjetas, DNI, teléfonos y emails.
- Los datos que aparecen en las imágenes y vídeos son de demostración.

---

## Tecnología

| Parte | Herramienta |
|---|---|
| App | PWA en HTML, CSS y JavaScript sin framework, con Vite |
| Base de datos y acceso | Supabase: PostgreSQL, Auth, Row Level Security, Edge Functions y Cron |
| Publicación | Vercel |
| Desarrollo | Con ayuda de herramientas de IA |

### APIs y datos externos

Todas son públicas y gratuitas, y la app no envía a ninguna de ellas datos personales.

| Uso | Fuente | Archivo del código |
|---|---|---|
| Libros (búsqueda, ISBN y portadas) | [Open Library](https://openlibrary.org/developers/api) | `src/mediateca-buscar.js` |
| Películas y juegos | [Wikidata](https://www.wikidata.org/wiki/Wikidata:Data_access) | `src/mediateca-buscar.js` |
| Series | [TVmaze](https://www.tvmaze.com/api) | `src/mediateca-buscar.js` |
| Música y podcasts | [iTunes Search API](https://performance-partners.apple.com/search-api) | `src/mediateca-buscar.js` |
| Alimentos por código de barras | [Open Food Facts](https://world.openfoodfacts.org/data) | `src/alimentacion.js` |
| Indicadores de Sociedad y Finanzas | INE, Eurostat, Banco Mundial, FMI y BCE | Funciones de carga de Supabase |

---

<p align="center">Simpleteca · en desarrollo</p>
