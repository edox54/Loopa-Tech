# Plan de SEO y medición: loopa.technology

Revisado el 2026-12-03 sobre el código de la rama actual y su build (44 páginas pre-renderizadas + 404).
No hubo acceso a Search Console, GA4, Tag Manager ni Meta: este plan sale del código, no de datos reales.
Los números de tráfico, consultas y conversiones se completan en la Fase 0.

## Resumen

La base técnica de SEO está bien hecha: HTML pre-renderizado, canonical, hreflang es/en/x-default,
Open Graph, JSON-LD (Organization, WebSite, WebPage, BlogPosting, BreadcrumbList), sitemap, robots,
llms.txt, redirecciones 301 del WordPress y Consent Mode v2 para GA4.

Lo que falta es **medir y convertir**, y **tener contenido**:

| # | Problema | Impacto |
|---|---|---|
| 1 | **El formulario de contacto no envía nada.** `handleSubmit` solo muestra el mensaje de gracias; los datos se pierden. | Crítico: cada lead del formulario se pierde |
| 2 | **El Meta Pixel y GTM se cargarían sin consentimiento.** `Analytics.tsx` los inyecta al abrir la página, sin mirar el banner de cookies. Hoy no se cargan porque no hay IDs; al ponerlos, se rompe lo que el banner promete. | Alto (legal y de confianza) |
| 3 | **Cero eventos de conversión.** No se mide clic en WhatsApp, Calendly, formulario, demo ni “Vende Loopa”. GA4 solo ve páginas vistas. | Alto: no se sabe qué canal trae clientes |
| 4 | **Riesgo de doble conteo.** GA4 está fijo en `index.html`; si además se pone `VITE_GA4_ID` o se agrega GA4 dentro de GTM, cada visita cuenta doble. | Medio |
| 5 | **Poco contenido indexable.** 6 servicios y 2 artículos. Casi no hay páginas que respondan búsquedas concretas. | Alto a mediano plazo |
| 6 | **El dominio aún no apunta al sitio nuevo** y `loopa.technology` no está en Search Console. | Bloquea todo lo demás |
| 7 | JavaScript principal de 145 KB (gzip). | Medio (Core Web Vitals en móvil) |

---

## Fase 0: accesos y línea base (semana 1)

Sin esto no se puede medir nada. Lo hace la cliente o nos da acceso.

- [ ] **Search Console**: crear la propiedad de **dominio** `loopa.technology` (registro TXT en GoDaddy). Darnos acceso de propietario o completo.
- [ ] **GA4**: confirmar que `G-VRB2FE6GH0` es de la cuenta de la cliente y darnos rol de Editor. Vincular GA4 ↔ Search Console.
- [ ] **Tag Manager**: decidir si se usa. Recomendación: **sí**, un contenedor `GTM-XXXX` como único punto de carga de GA4 y del Pixel (ver Fase 1).
- [ ] **Meta**: ID del Pixel desde Events Manager, verificar el dominio `loopa.technology` en Business Manager.
- [ ] **Línea base**, guardada antes de tocar nada: clics, impresiones y posición media por consulta (GSC, 3 meses); usuarios, fuentes y páginas de entrada (GA4); páginas indexadas vs. no indexadas (GSC → Páginas).
- [ ] Hacer la migración del dominio según `docs/MIGRACION-GODADDY.md` y enviar `https://loopa.technology/sitemap.xml` en GSC.

## Fase 1: medición correcta (semanas 1–2)

### 1.1 Arreglar el formulario de contacto (urgente)
Conectarlo a un destino real. Opciones, de más simple a más completa:
- **Formspree / Web3Forms / Getform** (correo a `asancho@loopa.technology`, sin servidor). Funciona igual en Vercel y GoDaddy.
- Una función serverless (solo Vercel) que envíe a correo o CRM.
- Webhook a HubSpot / el CRM que use la cliente.

Mostrar el “gracias” solo si el envío respondió bien, y mostrar un error si falla.

### 1.2 Una sola forma de cargar etiquetas
- Con GTM: quitar el gtag fijo de `index.html` y cargar **GTM** ahí mismo (estático, para que GSC pueda verificar), con su `<noscript>` al inicio del `<body>`. Dentro de GTM: etiqueta de Google (GA4) + Meta Pixel.
- Sin GTM: dejar el gtag de `index.html` y eliminar la rama GA4 de `Analytics.tsx`.
- En cualquier caso, `Analytics.tsx` deja de inyectar scripts por su cuenta.

### 1.3 Consentimiento que cumpla lo que dice el banner
- Consent Mode v2 por defecto en `denied` para todo (ya está para GA4).
- El **Meta Pixel** solo se carga después de “Aceptar” (en GTM: disparador con la condición de consentimiento, o `fbq('consent','revoke')` hasta aceptar).
- Si entra publicidad (Pixel, Google Ads), el banner pasa a dos categorías: **analítica** y **marketing**. Actualizar la política de privacidad (`/privacidad#cookies`) con Meta.

### 1.4 Eventos de conversión
Empujar al `dataLayer` desde el código y mapear en GTM a GA4 y Meta:

| Evento (dataLayer / GA4) | Dónde | Meta (estándar) | ¿Conversión clave? |
|---|---|---|---|
| `generate_lead` | Formulario enviado **con éxito** (con `servicio` y `presupuesto`) | `Lead` | Sí |
| `schedule_click` | Botones de Calendly (header, home, contacto, planes, footer) | `Schedule` | Sí |
| `whatsapp_click` | Botón flotante y CTA de home | `Contact` | Sí |
| `demo_click` | Botón “Demo” / login de la plataforma | `ViewContent` | No |
| `partner_click` | “Vende Loopa” | — | No |
| `video_play` | Video demo de la home | — | No |
| `email_click`, `phone_click` | `mailto:` y teléfono | `Contact` | No |

Parámetros comunes: `location` (header, home, footer…), `page_language` (es/en), `service_id` cuando aplique.
Marcar como **eventos clave** en GA4 los tres primeros. Si el presupuesto del formulario es “menos de 5000”, enviar `lead_quality: low` para filtrarlo en los informes.

### 1.5 Higiene de GA4
- Retención de datos a 14 meses; excluir tráfico interno (IPs de la oficina) y los dominios `*.vercel.app` y `localhost`.
- Vincular con Search Console (y con Google Ads si se invierte).
- Dimensiones personalizadas: `page_language`, `service_id`, `location`.

**Verificación de la Fase 1:** Tag Assistant + DebugView de GA4 + Meta Pixel Helper, probando con y sin aceptar cookies, en español e inglés.

## Fase 2: SEO técnico fino (semanas 2–3)

Ya está casi todo; quedan detalles.

- [ ] Arreglar la redirección de Vercel `/en/legal → /en/privacidad`: debe ir a `/en/privacy`. Agregar en `vercel.json` las mismas 301 de `/en/servicios`, `/en/nosotros`, etc. que ya tiene `.htaccess` (por si el sitio se queda en Vercel).
- [ ] Descripción de `/servicios`: nombra 4 de los 6 servicios; agregar Social Simulation y econometría.
- [ ] Revisar `og:locale es_EC`: si el público es toda LatAm, está bien como idioma base; no crear versiones por país sin contenido distinto.
- [ ] Schema `Service` en cada página de servicio (proveedor = la Organization, `areaServed`: Latinoamérica). Schema `FAQPage` solo donde haya preguntas visibles en la página.
- [ ] Core Web Vitals: medir con PageSpeed Insights (móvil) cuando el dominio esté activo. Si el LCP o el INP fallan, separar en chunks `motion`/`animejs` y lo que solo usa DataLab (el bundle principal pesa 455 KB, 145 KB gzip).
- [ ] Casos y DataLab: decidir con la cliente. Hoy están en `noindex` con clientes ficticios. O se quitan, o se reemplazan con casos reales (anonimizados si hace falta) y se indexan: son el mejor contenido de confianza que puede tener una consultora.
- [ ] Mantener el chequeo del build (`scripts/prerender.mjs`) como guardia: un `<h1>` por página, títulos ≤ 65, descripciones 70–170, títulos únicos.

## Fase 3: contenido y autoridad (mes 1 en adelante)

El cuello de botella real. Con 8 páginas de contenido es difícil posicionar.

**Palabras clave a validar en GSC / Keyword Planner** (español primero, mercado Ecuador y LatAm):
- Inventario: “overstock qué hacer”, “inventario de baja rotación”, “cómo rotar inventario”, “predicción de demanda retail”, “quiebre de stock”.
- IA aplicada: “consultora de inteligencia artificial Ecuador”, “agentes de IA para empresas”, “LLM privado empresa”.
- Datos: “limpieza de datos empresa”, “analítica predictiva Ecuador”, “econometría consultoría”.
- Social: “social listening Ecuador”, “simulación social”, “análisis de imagen política”.

**Ritmo:** 2 artículos al mes, en español y su versión en inglés, cada uno enlazado a un servicio (y el servicio de vuelta al artículo).
**Formato que convierte en B2B:** guía práctica + mini caso + CTA a Calendly o WhatsApp. Autor real (Ana Sancho) con página o perfil de LinkedIn en el schema `Person`.

**Primeros 6 temas sugeridos:**
1. Overstock: cuánto le cuesta realmente a un retailer (calculadora simple → herramienta enlazable).
2. Cómo predecir la demanda sin cambiar de ERP (complementa el artículo existente).
3. Agentes de IA en ventas B2B: casos reales en LatAm.
4. Limpieza de datos: checklist antes de un proyecto de IA.
5. Social listening vs. simulación social: cuándo usar cada uno.
6. Econometría aplicada a precios y promociones.

**Autoridad (enlaces y menciones):**
- Google Business Profile en Quito (categoría “Consultor de informática” o “Empresa de software”), con reseñas de clientes reales.
- Perfiles consistentes (nombre, web, teléfono) en LinkedIn, Clutch, GoodFirms, directorios de cámaras de comercio de Ecuador.
- Artículos invitados o entrevistas en medios de negocios de Ecuador; webinars con socios.
- Recuperar menciones a la marca sin enlace.

**IA y buscadores con respuesta generada:** `llms.txt` ya está. Sumar respuestas directas y cortas al inicio de cada artículo, datos propios citables y preguntas frecuentes visibles.

## Fase 4: rutina mensual

| Qué | Dónde | Meta |
|---|---|---|
| Páginas indexadas, errores, CWV | GSC | 0 errores; todas las páginas indexables en el índice |
| Consultas con impresiones y CTR bajo (posición 5–20) | GSC | Reescribir título/descripción de esas páginas |
| Leads por canal (orgánico, directo, social, pago) | GA4 | Saber qué canal trae `generate_lead` y `schedule_click` |
| Tasa de conversión por página de servicio | GA4 | Mejorar las que tengan visitas y no conviertan |
| Eventos y audiencias | Meta Events Manager | Calidad de coincidencia de eventos aceptable; audiencias de remarketing |

Un tablero en Looker Studio con GSC + GA4 resume esto en una sola página para la cliente.

## Qué puedo hacer ya en el código

Sin esperar a la cliente:
1. Capa de eventos `dataLayer` (Fase 1.4) en todos los CTA.
2. Pixel y GTM detrás del consentimiento; banner con dos categorías (Fase 1.3).
3. Correcciones de la Fase 2 (redirecciones de Vercel, descripción de servicios, schema `Service`).

Necesitan una decisión o un dato de la cliente:
- Destino del formulario (1.1) y cuenta del servicio.
- ID de GTM y del Pixel; si se usa GTM o no.
- Qué hacer con Casos y DataLab.
