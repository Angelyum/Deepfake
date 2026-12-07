# Informe de Proyecto y Campaña: Deepfakes y Medios Sintéticos

**Fecha de consulta de las fuentes:** 2026-12-03  
**Alcance del estudio:** 130 casos documentados en 9 categorías y 6 regiones geográficas.

---

## 1. Resumen Ejecutivo de la Base de Datos

La base de datos consolida **130 incidentes documentados** relacionados con el uso de deepfakes y medios sintéticos en nueve categorías y seis regiones. Cada ficha conserva una fuente individual verificable, su estado de confirmación y las cautelas metodológicas sobre autoría, técnica empleada o situación judicial.

### Totales por categoría y región

| Categoría | Total | América Latina | Europa | Asia | Norteamérica y el Caribe | África | Oceanía |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1. Fraude financiero por suplantación de ejecutivos | 14 | — | 4 | 3 | 7 | — | — |
| 2. Estafas de inversión con figuras públicas | 15 | 1 | 7 | 2 | 2 | 1 | 2 |
| 3. Estafas románticas con deepfake | 14 | — | 3 | 6 | 2 | — | 3 |
| 4. Fraude de identidad y KYC | 10 | 1 | 2 | 7 | — | — | — |
| 5. Extorsión/sextorsión con contenido sintético | 13 | 2 | 3 | 2 | 4 | — | 2 |
| 6. Imágenes íntimas sin consentimiento | 18 | 6 | 4 | 4 | 2 | 1 | 1 |
| 7. Desinformación electoral y política | 16 | 5 | 5 | 3 | 1 | 1 | 1 |
| 8. Daño reputacional | 15 | 3 | 2 | 4 | 5 | 1 | — |
| 9. Suplantación de funcionarios y autoridades | 15 | 4 | 4 | 4 | 3 | — | — |
| **Total** | **130** | **22** | **34** | **35** | **26** | **4** | **9** |

### Estado de verificación y tipo de fuente

| Categoría | Confirmado | Reportado | Alegado | Frustrado | Primaria | Secundaria |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 2 | 2 | 7 | 3 | 13 | 1 |
| 2 | 10 | 3 | 2 | 0 | 12 | 3 |
| 3 | 0 | 10 | 4 | 0 | 2 | 12 |
| 4 | 2 | 1 | 7 | 0 | 6 | 4 |
| 5 | 5 | 4 | 3 | 1 | 3 | 10 |
| 6 | 6 | 3 | 9 | 0 | 2 | 16 |
| 7 | 12 | 3 | 1 | 0 | 11 | 5 |
| 8 | 5 | 10 | 0 | 0 | 8 | 7 |
| 9 | 6 | 9 | 0 | 0 | 7 | 8 |
| **Total** | **48** | **45** | **33** | **4** | **64** | **66** |

### Hallazgos clave y criterios de depuración

- **Cobertura por volumen y confirmación:** Todas las categorías alcanzan al menos 10 fichas documentadas (la categoría 4 tiene exactamente 10). Si se aplica el criterio estricto de estado *confirmado*, solo las categorías 2 (10) y 7 (12) alcanzan la decena. «Confirmado» acredita el montaje, investigación oficial o acción judicial; «alegado» conserva la denuncia sin peritaje concluyente; «frustrado» registra intentos sin pérdida documentada.
- **Brechas regionales documentadas:** Las categorías 2, 6 y 7 registran casos en las seis regiones. En contraste, no se localizaron casos en América Latina, África u Oceanía para la categoría 1; en América Latina o África para la categoría 3; en Norteamérica y el Caribe, África u Oceanía para la categoría 4; en África para la categoría 5; en Oceanía para la categoría 8; ni en África u Oceanía para la categoría 9.
- **Criterios geográficos y técnicos:** Un caso representa un incidente, investigación, acción oficial o conjunto de piezas vinculadas a una misma operación. México se incluye en América Latina; Canadá, Estados Unidos y Trinidad y Tobago en Norteamérica y el Caribe; Rusia y Ucrania en Europa; Hong Kong en Asia; y el caso binacional Tailandia–Vietnam computa una vez en Asia. En la categoría 7 se depuraron las fichas 7–9 (C7-002 distingue el deepfake de la manipulación del cintillo de *Ukraine 24*, y C7-016 incorpora un caso australiano verificado por *ABC News*).
- **Estructura de archivos:** `categoria_01` a `categoria_09` en formato CSV más `resumen_categoria_region.csv`.

---

## 2. Arquitectura de la Campaña de Publicidad e Interconexión de Piezas

La estrategia de difusión del proyecto se ejecutó mediante un ecosistema de cuatro piezas ordenadas secuencialmente para maximizar el alcance, la retención y la consulta de datos abiertos, logrando que cada medio compartiera, republicara y redirigiera tráfico hacia los demás.

### 1. El Carrusel en Instagram
- **Función en la campaña:** Pieza de captación visual rápida y descubrimiento en redes sociales. Resume en tarjetas deslizables el volumen global de los 130 casos, el liderazgo regional de Asia (35) y Europa (34), y las categorías más frecuentes (imágenes íntimas sin consentimiento con 18 casos y desinformación electoral con 16).
- **Dinámica de interconexión y republicación:** La última diapositiva actúa como llamada a la acción directa hacia el **Vídeo en YouTube** y el enlace en perfil hacia la **Web en GitHub Pages**. Adicionalmente, las tarjetas del carrusel se republicaron de forma escalonada en *Stories* con enlaces directos al vídeo y a la infografía de YouTube.

### 2. El Vídeo en YouTube
- **Función en la campaña:** Pieza audiovisual principal de profundización narrativa. Expone en detalle las nueve tipologías de fraude y manipulación, explica la diferencia metodológica entre fuentes primarias (64) y secundarias (66), y contextualiza el impacto real de los medios sintéticos.
- **Dinámica de interconexión y republicación:** Conecta con el resto del ecosistema a través de enlaces destacados en la descripción, el comentario fijado y las pantallas finales hacia la **Infografía en YouTube** y la **Web en GitHub Pages**. A su vez, extractos breves del vídeo se republicaron en Instagram para reforzar el alcance del carrusel inicial.

### 3. La Infografía en YouTube
- **Función en la campaña:** Pieza gráfica de síntesis publicada en el entorno de YouTube (*«Deepfakes que se propagan: Una mentira digital, un alcance real»*) que complementa la base de casos con evidencia académica sobre viralidad en redes sociales.
- **Datos adicionales integrados en la infografía:**
  - **Fuente académica:** Corsi, G. et al. (2024), *The Spread of Synthetic Media on X*, Harvard Kennedy School Misinformation Review.
  - **Métricas de alcance:** Análisis de **556 publicaciones** de deepfakes en X (2022–2023) que acumularon **más de 1.500 millones de visualizaciones** en total.
  - **Conclusiones clave:** Los videos deepfake presentan *menor frecuencia* de compartición que los auténticos, pero registran *mayor impacto político* (aparecen más en contextos políticos y de propaganda) y logran un *gran alcance* en poco tiempo.
- **Dinámica de interconexión y republicación:** Incluye dos códigos QR integrados en su diseño inferior (**«Ver el Video»** y **«Explorar la Web»**) que enlazan directamente con el **Vídeo en YouTube** y la **Web en GitHub Pages**. Asimismo, esta pieza gráfica se republicó en Instagram y se incrustó en la web para mantener coherencia visual en todos los puntos de contacto.

### 4. La Web en GitHub Pages
- **Función en la campaña:** Repositorio central y punto de consulta abierta del proyecto. Presenta las tablas completas de los 130 casos por categoría y región, las notas metodológicas y el acceso directo para descargar los 10 archivos CSV de la investigación.
- **Dinámica de interconexión y republicación:** Funciona como destino final de convergencia donde desembocan los enlaces del **Carrusel en Instagram**, la descripción del **Vídeo en YouTube** y el código QR de la **Infografía en YouTube**. Dentro de la propia página se embeben tanto el vídeo como la infografía, cerrando el circuito de republicación y facilitando que los visitantes compartan cualquiera de los formatos.