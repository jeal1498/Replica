# Checa: análisis de competencia, web y ASO

**Fecha:** 30 nov 2026 · **Fuentes:** repo `jeal1498/APK-CHECA` (código y `CLAUDE.md`), base de datos de Supabase (proyecto de Checa), Google Play México (leído con navegador el 30 nov), webs de los competidores y búsqueda web.
**Regla:** nada inventado. Donde un dato no se pudo verificar, lo digo.

---

## 0. Veredicto (lo corto)

**Sí vale la pena seguir, pero no como hasta ahora.** La demanda existe y está probada (el líder tiene más de 100 mil descargas). El problema es que Checa hoy no tiene tracción (10+ descargas en Play, $0 cobrados), es la más cara de Latinoamérica y compite contra al menos 10 apps casi idénticas.

Las reseñas de la competencia dicen lo mismo una y otra vez: **«no lee los viajes», «se apaga sola» y «me cobraron y no puedo cancelar».** Checa le ha invertido más que nadie a medir y mejorar la lectura. Esa es la única ventaja real que tiene, y hoy no la está vendiendo.

**Recomendación:** 4 meses más, con un criterio claro para dejarla (sección 8). Durante ese tiempo:
1. No agregar más funciones.
2. Bajar el precio.
3. Vender la confiabilidad.
4. Arreglar el ASO.

---

## 1. Qué es Checa (lo que entendí del código)

| | |
|---|---|
| **Qué hace** | Cuando llega una oferta de Uber o DiDi, lee la pantalla (OCR en el teléfono con ML Kit, o el texto del servicio de accesibilidad) y muestra un pop-up con: ganancia neta después de gasolina y desgaste, $/hora, $/km y un semáforo 🟢🟡🔴 según las metas del conductor. |
| **Para quién** | Conductores de Uber y DiDi en México con Android, sobre todo los que usan las dos apps a la vez (incluso en tablet con pantalla dividida). |
| **Cómo** | Kotlin nativo, UI programática, Supabase (cuentas, licencias, auditoría), revisión en segundo plano con IA de visión (DeepSeek o Haiku, invisible para el conductor) y cobros con Google Play Billing (10.90, en revisión de Google). |
| **Extras** | Zonas bloqueadas con mapa, filtros de recogida y duración, tarifa mínima, desgaste por conceptos, Mi día, Mejores horas, widgets, SOS, QR para pasajeros, voz y vibración, comparador de 2 ofertas. |
| **Precio** | Beta gratis hasta el 31 ene 2027. Después: $119/mes · $589/6 meses · $1,059/año MXN (37 fundadores con −40 %). |
| **Calidad de lectura** | Lectura completa de ofertas normales: **89.9 %** (10.85). Banco de pruebas: **274 de 316** (86.7 %). Meta: 93 %. Es decir, **1 de cada 10 ofertas sale incompleta o mal**. |

### Tracción real (Supabase, 30 nov 2026)
| Métrica | Valor |
|---|---|
| Cuentas creadas (total) | **88** (45 en los últimos 30 días) |
| Cuentas con equipo activo en los últimos 7 días | **30** (6 en las últimas 24 h, 16 en 3 días) |
| Conductores con revisiones de IA (30 d) | 13 (20,713 revisiones) |
| Descargas en Google Play | **10+** (la ficha no tiene ni calificación) |
| Visitas únicas a la web (30 d) / clics de descarga | 269 / 27 |
| Ingresos cobrados | **$0** (15 filas en `pagos`, todas en $0: pruebas) |
| Altas por semana | 2, 11, 29, 1, 8, 20, 5, 12 (oct–nov): sin tendencia de crecimiento; los picos coinciden con campañas |

**Lectura honesta:** unos 30 usuarios semanales, todos con la app gratis. Todavía nadie ha pagado. La retención es aceptable para una beta (~1 de cada 3 cuentas sigue activa), pero la base es mínima.

---

## 2. Competidores (mundial)

### 2.1 Directos en Latinoamérica (leen la oferta y muestran semáforo)
Datos de Google Play México leídos el 30 nov 2026. «—» = sin dato.

| App | País de origen | Descargas | ★ (opiniones) | Precio | Apps que lee | Nota |
|---|---|---|---|---|---|---|
| **Ruta Rentable** (WSB Coding) | AR/MX | **100 mil+** | 4.1 (3.85 mil) | prueba de 3 días, suscripción (precio no publicado) | Uber, DiDi, Cabify | **Líder.** También en iPhone. Su web dice «+200.000 conductores» y 4.5★ (cifras suyas, no las de Play). Video en la ficha. |
| **Mystro** | EE. UU. | 100 mil+ | 4.7 (6.47 mil) | US$18.99/mes · US$139.99/año | Uber, Lyft, DoorDash, DiDi | Acepta y rechaza viajes solo. Lyft llegó a bloquearla. |
| **Rinde** (Don Uberto) | AR/UY/CR | 50 mil+ | — | Premium sin precio publicado | Uber, DiDi, Cabify | Canal de YouTube con 146 mil suscriptores: la distribución es de un creador de contenido. |
| **StopClub / GigU** | Brasil | — (dice 700 mil+ usuarios) | — | R$9.90–49.90/mes | Uber, 99, iFood | Uber la demandó; el tribunal de São Paulo le dio la razón a StopClub (ago 2023). Esto no aplica en México. |
| **Viaje Rentable** (Netche) | AR | 5 mil+ | 3.6 (228) | gratis con anuncios + premium (~US$5) | Uber, DiDi, Cabify, inDrive, Rappi | Tiene plan gratis de verdad. Ofrece zonas de la comunidad. |
| **DecideRider** | CL | 5 mil+ | 4.6 Play / 4.4 iOS (según su web) | CLP 3,490/mes · 27,990/año, 14 días gratis | Uber, DiDi, inDrive, Cabify | 13 países, en iPhone con grabación de pantalla. |
| **KmJusto** | CR | 1 mil+ | — | gratis 10 lecturas/día · US$4.50/mes | 10 apps | Plan gratis limitado y cotizador privado. |
| **Viaje Pro** | — | 1 mil+ | 4.2 (37) | — | Uber, DiDi, Cabify | Mismo texto de ficha que Ruta Rentable. |
| **RutaPro** | **MX** | — (dice «5K+ activos») | dice 4.9 | **$65/mes · $169/trim · $590/año · $2,200 de por vida** MXN, 14 días gratis | Uber, DiDi | **El rival más directo en México:** misma propuesta, a la mitad del precio. Empresa constituida (S.A.P.I.). |
| **RadarFlow** | — | 100+ | — | — | Uber, DiDi, Cabify, inDrive | Nueva, ya posicionada en «calculadora viajes». |
| **Checa** | MX | **10+** | sin calificación | $119/mes · $589/6 m · $1,059/año | Uber, DiDi | — |

Otras que salieron en la búsqueda: Viaje Smart, Ganancias Pro, Kilómetro (VRojas Labs), Ruta Pro Max (Hotmart). En EE. UU., además: Para y Gridwise (análisis después del viaje, no en el momento).

### 2.2 La amenaza que no es una app: Uber
- Uber está probando en «ciudades seleccionadas» una etiqueta nativa de **ganancia estimada por km** en cada solicitud ([blog de Uber, 14 may 2026](https://www.uber.com/us/en/blog/piloting-estimated-earnings-per-kilometer-on-trip-requests)). El piloto de 2025 fue en Chile, Argentina y **México**.
- El propio lector de Checa ya lee la línea `$10.15/km est.` de Uber: **en México Uber ya muestra $/km bruto.**
- Lo que Uber **no** muestra: la neta después de gasolina, la recogida y la comparación con DiDi. Ese es el hueco que queda.

### 2.3 Riesgos de plataforma
1. **Google y la accesibilidad:** la política de Play exige declarar y justificar el uso del servicio de accesibilidad. Android 17 lo restringe con la Protección avanzada ([Malwarebytes, mar 2026](https://www.malwarebytes.com/blog/mobile/2026/03/google-cracks-down-on-android-apps-abusing-accessibility)). Un cambio de política puede sacar de Play a todas estas apps.
2. **Uber cambia su pantalla y la lectura se rompe.** Una reseña de Ruta Rentable: *«lastima que uber actualizo su app y ahora no muestra los kilómetros de recogida ni de ruta motivo por el cual la app ya no arroja ningún mensaje»*.
3. **Uber advierte por las capturas.** Otra reseña: *«despues que sacas algunas ahora sale una advertencia de uber te pueden cancelar la cuenta»*. Es un solo caso, sin verificar.
4. **Apps de banco:** *«ninguna de mis aplicaciones del banco funciona el banco las bloque por seguridad»*. Le pasa a cualquier app con accesibilidad, también a Checa.

---

## 3. Lo que dicen los usuarios de la competencia

**Muestra:** unas 83 reseñas recientes de Google Play (jul–nov 2026): unas 33 de Ruta Rentable, unas 42 de Viaje Rentable y 8 de Viaje Pro. No encontré hilos de Reddit ni de Facebook. **Es una sola fuente (Google Play)**: tómalo como señal, no como estadística. Las citas son textuales.

### 3.1 Lo que odian
| # | Problema | Reseñas | Citas |
|---|---|---|---|
| 1 | **No lee, o deja de leer y se desconecta** | ~19 | *«la app dejo de leer los viajes, envié mensaje a soporte … no me resolvieron nada»* (Kankys 69, 10 sep) · *«la app deja de andar cuando quiere .. mientras voy con un viaje»* (Martín Ontivero, 22 sep) |
| 2 | **Cobros y cancelación** (no pueden cancelar, cobros no esperados) | ~9 | *«no sé puede cancelar suscripción … realiza el cargo en todas tus tarjetas»* (David Aretr, 18 oct) · *«después de los tres días "gratis" se me descontó $69.400»* (gonzalo suarez, 3 jul) |
| 3 | **Cálculos mal o colores que cambian** | ~11 | *«No sabe que tarifa tomar y te decide sobre todas las tarifas en Didi»* (Rodolfo Campos, 25 nov) · *«en lugar de 24, solo reporta 4»* (Felipe de Jesús Estrada, 17 oct) · *«te sale en verde y a los egundos en amarillo»* (Cristian Macedo, 24 oct) |
| 4 | **Lentitud y teléfono lento** | ~9 | *«Te hace lento el teléfono … Las notificaciones quedan ocultas»* (Matias H. Moro, 7 sep) · *«en gama media .. un desastre la App lee tarde»* (diego Fsa, 29 sep) |
| 5 | **Permisos y privacidad** | 3 (poca evidencia) | *«pide tener el control del teléfono y esto es grave»* (Mecanico, 5 nov) |

### 3.2 Lo que piden
- Pop-up **durante un viaje en curso** (Jorge López, Martín Ontivero).
- Recogida **de 1 km y por minutos** (Ismael López: *«no forzar que solo una pueda poner a 2km»*). **Checa tiene el mismo límite: 2/3/4 km.**
- Botón para cerrar el cuadro sin apagar la app (Diego Alvarez). Checa ya lo tiene.
- Aviso de que la app sigue encendida (Álvaro González). Checa ya lo tiene («¿Terminaste?»).
- Varios perfiles: ciudad, carretera (Carlos Gajardo).
- **$/h o $/km en grande**, no la neta (Kevin Lpoe: *«la ganancia del viaje neto en chico por qué eso ya se ve en la app»*). Ojo: Checa hace lo contrario.
- Filtros condicionales (Bob El Constructor).
- Uber Eats y Envíos Extra (José Luis Vargas, Hernán Medina).

### 3.3 Lo que nadie resuelve (aquí está el posicionamiento)
- **Confiabilidad medible.** Ningún competidor publica cuánto acierta. Checa sí lo mide (89.9 %, banco de 316 ofertas, revisión diaria).
- **Soporte que contesta.** Varias quejas son de soporte que no resuelve; Checa tiene WhatsApp directo con el creador.
- **Cobro honesto y fácil de cancelar.** Es la queja #2 del mercado.

---

## 4. Checa contra la competencia: lo que sí y lo que no

**A favor**
1. Pantalla dividida y tablet con dos pop-ups: no vi a otro competidor que lo ofrezca.
2. Lectura medida y auditada cada semana: es el problema #1 del mercado.
3. Neta real con desgaste por conceptos y zonas por origen y destino.
4. Todo pasa en el teléfono, con cobro solo por Google Play (se cancela desde Play).
5. Marca cuidada y coherente.

**En contra**
1. **Precio:** $119/mes contra $65 de RutaPro, unos US$4.50 de KmJusto y planes gratis en Viaje Rentable y KmJusto. Es la opción más cara de Latinoamérica, sin reseñas que lo respalden.
2. **Sin prueba social:** 10+ descargas y 0 calificaciones en Play. El líder tiene 3,850 opiniones.
3. **1 de cada 10 lecturas falla:** todavía no alcanza para vender «confiable».
4. **Demasiadas funciones** (SOS, QR, widgets, Clientela, Mejores horas…) para un equipo de una persona. Cada función nueva es más superficie que se puede romper.
5. **Costo operativo escondido:** Eduardo revisa 100 ofertas al día, más la IA de visión, más una versión por semana. No escala.
6. Solo Android, solo México, solo Uber y DiDi (sin inDrive, que tiene 200 millones de viajes en México en 2025).

---

## 5. La web: jeal1498.github.io contra la competencia

| | Checa | Ruta Rentable | RutaPro (MX) | DecideRider | KmJusto | Mystro |
|---|---|---|---|---|---|---|
| Titular claro | ✅ «Antes de aceptar CHECA cuánto te queda» | ✅ | ✅ | ✅ «Decide en 5 s» | ✅ | ✅ |
| Demo interactiva | ✅ (carrusel y deslizadores: la mejor) | ❌ | ❌ | animación | ❌ | ❌ |
| Video | ❌ | ✅ YouTube | «próximamente» | ❌ | ❌ | ❌ |
| Prueba social | ❌ nada | ✅ testimonios, «+200k» | ✅ testimonios, «5K+» | ✅ 6 citas, ★ | ❌ | ✅ «100k drivers», prensa |
| Precios visibles | ✅ | ❌ | ✅ (más baratos) | ✅ | ✅ | ❌ |
| Plan gratis o prueba | «gratis hasta 31 ene» | 3 días | 14 días | 14 días | gratis 10/día | — |
| Dominio propio | ❌ (`github.io`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Blog o SEO | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| Aviso de independencia | ✅ | ❌ | parcial | ❌ | ✅ | ❌ |

**SEO técnico de Checa (revisado en el HTML):**
- Bien: un solo `<h1>`, 9 `<h2>`, `meta description`, `canonical`, Open Graph y Twitter con imagen 1200×630, `lang="es-MX"`.
- Falta: **`sitemap.xml` (da 404)**, **`robots.txt`** (devuelve la página de redirección), **datos estructurados JSON-LD** (`SoftwareApplication`, `FAQPage`), **dominio propio**, el enlace de WhatsApp que promete el FAQ y páginas que atraigan búsquedas.

**Qué cambiar (por impacto):**
1. **Dominio propio** (p. ej. `checa.mx` o `checa.app`; verifica disponibilidad). Hoy la web y la marca dependen de una URL personal de GitHub.
2. **Prueba social real:** pedir a los 37 fundadores reseñas honestas en Play y testimonios con permiso. Nunca reseñas falsas: son ilegales y Google las borra.
3. **Agregar un video de 30–60 s** del pop-up en una oferta real (ya existe material en `checa-videos`).
4. **Calculadora web gratis** («¿cuánto me deja este viaje?») como página de SEO: nadie la tiene y atrae búsquedas como «cuánto gana un chofer de Uber por km».
5. JSON-LD de `SoftwareApplication` y `FAQPage`, `sitemap.xml` y `robots.txt`.
6. **Página «Por qué Checa lee mejor»** con el % de lectura publicado y su denominador. Nadie más lo hace.

---

## 6. ASO (Google Play)

### 6.1 Dónde aparece hoy Checa en Play México (búsqueda del 30 nov)
| Búsqueda | Posición de Checa | Quién gana |
|---|---|---|
| «rentabilidad viajes» | **#3** | Ruta Rentable #1, Viaje Rentable #2 |
| «calculadora viajes uber didi» | **no aparece en el top 22** | Ruta Rentable #1, Viaje Rentable #3, RadarFlow #7 |
| «ganancia por km conductor» | **no aparece** | Ruta Rentable #1, Viaje Rentable #4, Ganancias Pro #7 |
| «app para conductores uber» | **no aparece** | Ruta Rentable #14, Mystro #17 |
| «checa» | #2 (detrás de «Checa Auto») | — |

**Diagnóstico:** solo aparece con la frase exacta de su título. El nombre «Checa» compite con checadores de asistencia y apps de consulta. Sin descargas ni calificaciones, Play no la sube.

### 6.2 Título (máx. 30 caracteres)
- Actual: «Checa: Rentabilidad de viajes» (29). Solo gana en «rentabilidad».
- Propuesto en el repo: «Checa: Calculadora de viajes» (28). **Mejor**: «calculadora de viajes» es la frase con la que ganan Ruta Rentable y RadarFlow.
- Alternativa a probar después: «Checa: Calculadora conductores» (30).

### 6.3 Descripción corta (máx. 80)
- Propuesta del repo: «Evalúa al instante la ganancia real por km y hora de tus viajes en plataforma.» (78). Le faltan «conductores» y «calculadora».
- **Recomendada:** «Calculadora para conductores: ganancia neta, por km y por hora de cada viaje.» (77).

### 6.4 Descripción larga
- Que la primera línea repita: calculadora de viajes, conductores, Uber y DiDi (permitido en la larga para indicar compatibilidad, como hacen todos), ganancia por km, por hora y neta.
- Palabras que usa la competencia y le faltan a Checa: **«chofer», «choferes», «copiloto», «rentable», «filtrar viajes», «antes de aceptar», «semáforo», «gasolina», «Cabify» o «inDrive»** (solo si de verdad los lee).
- La versión de la ficha activa todavía dice «Checa se ofrece gratis durante el lanzamiento». **Hay que actualizarla con los planes de pago** antes de que Play lo marque.

### 6.5 Fuera del texto (pesa más que el texto)
1. **Calificaciones:** pedirlas dentro de la app con la API In-App Review de Google, después de 5 lecturas buenas (nunca después de un error).
2. **Video de vista previa** en la ficha: Ruta Rentable lo tiene.
3. **Capturas:** las dos primeras con el pop-up sobre una oferta y el texto grande «Te quedan $93».
4. **Nombre del desarrollador:** «Checa Apps» está bien; mantenerlo.
5. **Respuestas a reseñas** en menos de 24 h: Play lo toma en cuenta, y es justo lo que la competencia no hace.

---

## 7. Plan de arreglos (evidencia × costo)

| # | Qué hacer | Tamaño | Evidencia |
|---|---|---|---|
| 1 | **Congelar las funciones nuevas.** Solo lectura, estabilidad y que no se apague | — | Queja #1 del mercado (~19 reseñas) |
| 2 | **Pop-up también durante un viaje en curso** (probar que funcione) | S–M | 2 reseñas directas |
| 3 | **Recogida en 1 km y en minutos** (hoy 2/3/4 km) | S | 1 reseña directa, y la competencia tiene el mismo hueco |
| 4 | **Plan gratis limitado** (p. ej. 10–15 lecturas al día) y precio de entrada de **$59–79/mes** | M | KmJusto y Viaje Rentable tienen plan gratis; RutaPro cobra $65 |
| 5 | **Cancelación clara**: botón «Cancelar en Google Play» dentro de Cuenta y aviso 2 días antes de cobrar | S | Queja #2 (~9 reseñas) |
| 6 | **Opción de mostrar $/h o $/km en grande** | S | 1 reseña |
| 7 | **In-App Review** y respuesta a reseñas | S | ASO, sección 6.5 |
| 8 | **Publicar el % de lectura** en la web y en la ficha | S | Nadie lo hace |

---

## 8. Ángulo y criterio para dejarla

### Posicionamiento recomendado
> Para conductores de Uber y DiDi **cansados de apps que no leen el viaje o se apagan solas**, Checa **lee cada oferta y te dice cuánto te queda, y publica cuánto acierta**.
> Evidencia: queja #1, con ~19 reseñas en 3 apps competidoras.

Otras dos opciones:
- «La única que lee Uber y DiDi a la vez, incluso en tablet» (pantalla dividida: nicho chico pero sin competencia).
- «Sin cobros sorpresa: se cancela con un toque» (queja #2).

### Criterio para seguir o dejarla (decídelo hoy, revísalo el 31 mar 2027)
| Señal | Seguir | Dejarla por la paz |
|---|---|---|
| Conductores activos por semana | ≥ 200 | < 75 |
| Suscriptores que pagan | ≥ 50 | < 15 |
| Calificación en Play | ≥ 4.2 con ≥ 50 opiniones | < 3.8 |
| Lectura completa | ≥ 93 % | sigue en ~90 % |
| Horas de Eduardo a la semana | ≤ 10 | > 20 sin ingresos |

**Por qué estos números:** con 50 suscriptores a ~$80 se cubre la IA, Supabase y la cuenta de Play, y se valida que alguien paga. Si con el precio bajo, el plan gratis y el ASO corregido no llega a 15 pagos en 2 meses de cobro, el mercado ya eligió a Ruta Rentable o RutaPro y seguir es gastar tiempo.

**Alternativa si se deja:** el lector (Parser, banco de 316 ofertas, auditoría) es el activo más valioso. Se podría ofrecer a una flotilla o a un competidor como licencia, en lugar de tirarlo.

---

### Fuentes
- Uber, etiqueta de $/km: https://www.uber.com/us/en/blog/piloting-estimated-earnings-per-kilometer-on-trip-requests
- Uber contra StopClub: https://tecnoblog.net/noticias/entenda-a-disputa-entre-uber-e-stopclub-nos-tribunais/
- Accesibilidad en Android 17: https://www.malwarebytes.com/blog/mobile/2026/03/google-cracks-down-on-android-apps-abusing-accessibility
- Política de accesibilidad de Play: https://support.google.com/googleplay/android-developer/answer/10964491
- Webs: https://rutarentable.app/ · https://rutapro.app/mexico · https://kmjusto.com/ · https://deciderider.app/ · https://donuberto.com/ · https://mystrodriver.com/ · https://site.stopclub.com.br/
- Fichas de Play: `com.wsb.dalehelperdriver`, `com.viajerentable.app`, `com.eduardo.viajepro`, `com.rinde.rindeapp`, `cr.kmjusto.app`, `com.deciderider.app`, `com.gilabs.radarflow`, `com.mystrodriver`, `com.jeal1498.checa`
- Mystro, precio: https://apps.apple.com/us/app/mystro-driver/id1524407919
- Reforma laboral (~658–700 mil trabajadores de plataformas en México): https://www.hrw.org/es/news/2024/12/26/mexico-avanza-en-la-proteccion-de-los-derechos-de-las-personas-trabajadoras-de
- inDrive en México: https://dplnews.com/indrive-completa-200-millones-de-viajes-en-mexico-2025/

**Límites de este análisis:** las reseñas son solo de Google Play (unas 83). No pude leer gigu.com.br ni viajesmart.net. Las cifras de usuarios de los competidores que vienen de sus propias webs no están verificadas. Las conversiones de moneda son aproximadas.
