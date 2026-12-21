# Casos reales | Directoria — 17 sistemas de IA funcionando

Lo que ya funciona con Director IA: 17 sistemas construidos y corriendo, en el negocio
propio de su fundador, para clientes y como herramientas de uso diario. Ordenados por el
problema que resuelven. Los nombres de los clientes se omiten; los números son reales.

- **Página:** https://www.directoria.pe/casos/
- **Inicio:** https://www.directoria.pe/ (versión Markdown: https://www.directoria.pe/index.md)
- **WhatsApp:** +51 959 546 590 · **Correo:** contacto@directoria.pe

## 01 · Licitaciones del Estado

### Del PDF de las bases al informe de estrategia — *en producción*

Entra el código del procedimiento del SEACE o el PDF de las bases y sale un informe de 11
secciones: requisitos, factores de evaluación, bonificaciones, riesgos de las bases y a
qué precio conviene ofertar. Cruza cada base con 404 586 contrataciones reales del
Estado. Detecta artículos mal citados, anexos inexistentes y plazos contradictorios. La
revisión de un especialista baja de 4-6 horas a 30-45 minutos por informe. Probado con
una obra de S/ 2,6 M y una consultoría de obra de S/ 1,73 M.

### Radar de convocatorias — *en producción*

Antes de las 7:00, cada empresa suscrita recibe por WhatsApp las convocatorias nuevas
desde su último resumen, comparadas con su perfil, con un veredicto: POSTULAR, EVALUAR o
DESCARTAR. Primera corrida real: 907 convocatorias de siete días, 895 descartadas por un
filtro sin costo, 12 calificadas con IA, 1 para postular (calce 78/100). Fuente: datos
abiertos de contrataciones (OCDS), con 3-4 días de rezago que el radar mide y declara.

### Observatorio de entidades compradoras — *edición mensual*

Tablero por entidad pública: plan de compras 2026 ítem por ítem (14 543 ítems), 1 121
convocatorias de 39 entidades con enlace a sus bases y 30 105 adjudicaciones 2023-2026
con ganador, valor referencial y baja. Descarga en CSV.

### Prospección de constructoras — *cada día, 7:30*

Lote diario de diez empresas de obra para contactar, elegidas cruzando quién compite y
quién gana en el SEACE. Lo ganado en consorcio cuenta como victoria. El envío de
mensajes es manual a propósito.

## 02 · Ventas y atención

### Clara, agente de WhatsApp — *funcionando*

Atiende el WhatsApp de Doctor Limpieza (limpieza de colchones, muebles y tapices en
Chiclayo) sobre la API oficial de Meta: responde en segundos, interpreta fotos, transcribe
notas de voz con Whisper y cotiza con el catálogo real. Registra la ficha del cliente en
un CRM y hace seguimiento a quien cotizó. Escala a una persona por Telegram con el
contexto completo; lo que responde una persona queda marcado y la automatización no lo
pisa. Stack: WhatsApp Cloud API, n8n, Claude.

### Armando, asistente personal — *uso diario*

Asistente en un chat de Telegram que corre en máquina propia. Por voz o texto gestiona el
calendario, busca en el correo, redacta borradores, consulta notas de trabajo y envía un
resumen a las 7:00. Redacta correos pero tiene prohibido enviarlos.

## 03 · Marketing con IA

### Agencia de marketing de seis especialistas de IA — *nuevo, diciembre 2026*

Estratega, copywriter, diseñador gráfico, editor de video, trafficker de Meta y analista,
coordinados por un director de cuentas. Cada uno lee el expediente del cliente (catálogo,
precios, márgenes, pauta probada). El trafficker solo crea borradores: nada se publica ni
gasta sin aprobación. Primer encargo: el cierre de una campaña de diciembre que llevaba
20 días sin salir, cortada el 1 de diciembre por un pago pendiente; gastó S/ 258 (no S/ 800) y trajo 107
conversaciones a S/ 2,42.

### Campañas de Meta que terminan en WhatsApp

Agosto 2026: 106 conversaciones a S/ 2,20, CTR 6,32 %. Diciembre 2026: 107 a S/ 2,42.
Medidas por conversación que pasa del saludo, no por clic.

### Del video del celular al Reel publicado — *automático*

Whisper transcribe, un modelo local escribe el texto y ffmpeg monta el video con GPU en
3-4 segundos. Se publica con un botón.

### Comentarios que no se quedan sin respuesta — *cada 10 minutos*

Las consultas simples en la página de Facebook se responden solas y llevan al WhatsApp;
quejas y preguntas concretas llegan con una respuesta sugerida para aprobar. Probado con
126 comentarios reales antes de encenderlo.

### Propuestas en video, una por cliente

Video corto por prospecto con su propio negocio en pantalla, generado con código
(Remotion): cambiar de cliente es cambiar los datos.

## 04 · Web y visibilidad

### Web de pyme que carga en 2 segundos en 4G — *en el aire*

doctorlimpieza.pe rehecha con Astro. Lighthouse en celular con 4G: antes 6,1 s, 70 de
rendimiento y 649 KB; ahora 1,9-2,1 s, 98-99 (tres corridas, con píxel de Meta), 100 en
accesibilidad y 380 KB. HTML estático en Cloudflare Pages: hosting S/ 0 al mes.
https://doctorlimpieza.pe/

### Web preparada para que la lean las IA — *medido*

Datos estructurados, HTML legible sin JavaScript y versión en Markdown para agentes.
directoria.pe pasó de 50 a 96 sobre 100 en una sesión; doctorlimpieza.pe está en 93
(escáner propio de preparación para agentes).

## 05 · Laboratorio

### Puente Live — *en producción*

Traductor de voz en tiempo real entre dos celulares con audífonos, con código de cuatro
letras y sin app que instalar. Probado español ↔ turco. Va camino a kits de alquiler
para hoteles y eventos.

### Segundo cerebro en texto plano

Conocimiento de trabajo en Markdown con historial en git; dos agentes de IA de distintos
proveedores trabajan sobre él con reglas de turno.

### Equipos de IA que se revisan entre sí

Un modelo planifica, otro ejecuta y un tercero revisa antes de entregar.

### IA en local

Transcripción, voz en español, música original y animación de fotos en GPU propia, sin
enviar datos a la nube.

---

¿Cuál de estos necesita tu negocio? WhatsApp: https://wa.me/51959546590

*IA práctica, resultados reales.*
