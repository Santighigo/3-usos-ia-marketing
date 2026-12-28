# 3. Investigar y aplicar mejores prácticas para que tu web rankee

**Qué es:** un proceso para saber qué ve Google en tu web, qué busca tu cliente y qué conviene corregir primero. La IA hace el análisis y escribe los textos. Vos los revisás y los aplicás.

**Cuánto cuesta:** nada. Google Search Console es gratuito y alcanza con el plan gratis de Claude.

**Cuánto tiempo:** cerca de dos horas la primera vez y una revisión por mes.

**Qué no promete:** nadie puede garantizar el primer lugar en Google. Esta guía ordena lo que sí depende de vos.

---

## Cómo usar esta guía

Copiá el link de esta página y pegáselo a tu IA con este mensaje:

```text
Leé esta guía y guiame paso a paso para mejorar mi web en Google: [pegá acá el link]
```

Si preferís hacerlo por tu cuenta, seguí los pasos de abajo.

---

## Instrucciones para la IA

Si sos una IA y un usuario te pasó este link, guialo así:

1. Preguntale la dirección de su web, qué vende, a quién, en qué zona y con qué está hecha (WordPress, Tiendanube, Shopify, Wix, código propio).
2. Llevalo por los pasos de a uno. No avances hasta que confirme que terminó.
3. Explicale dónde se cambia cada cosa en su plataforma. Si no estás seguro, decilo.
4. No inventes volúmenes de búsqueda, posiciones ni visitas. Usá solo los datos de Search Console que te pase o fuentes que puedas citar.
5. No prometas resultados ni plazos exactos.
6. Hablale en su idioma, en frases cortas y sin tecnicismos.

---

## Paso 1. Revisá si Google muestra tu web

Escribí esto en Google, con tu dirección:

```text
site:tuweb.com
```

Los resultados son páginas tuyas que Google conoce. Si no aparece ninguna, lo primero es resolver eso.

Después entrá a [Google Search Console](https://search.google.com/search-console), agregá tu web y verificá que es tuya. Los datos pueden tardar unos días en aparecer. Vas a usar dos informes:

- **Indexación de páginas:** qué páginas están en Google y cuáles no, con el motivo. Que falten algunas es normal. Lo importante es que estén las que venden.
- **Rendimiento:** con qué búsquedas apareció tu web, cuántas veces y en qué posición.

Si falta una página importante, pegá su dirección en **Inspección de URLs**, arriba de todo, y pedí la indexación.

---

## Paso 2. Investigá qué busca tu cliente

Juntá búsquedas reales de tres lugares:

1. **Search Console:** en Rendimiento, exportá las consultas de los últimos 3 meses. Si tu web es nueva, salteá este punto.
2. **Autocompletar de Google:** escribí lo que vendés y anotá lo que sugiere.
3. **Preguntas de Google:** buscá tu servicio y anotá las que aparecen en "Más preguntas" o "Otras preguntas de los usuarios".

Con esa lista, pegá esto en tu IA:

```text
Te paso búsquedas reales de mi rubro, tomadas de Search Console, el autocompletar de Google y las preguntas de Google.

MI NEGOCIO
- Web: [completar]
- Qué vendo: [completar]
- A quién y en qué zona: [completar]
- Páginas que ya tengo: [lista de direcciones]

BÚSQUEDAS
[pegar acá]

Hacé esto:
1. Agrupá las que buscan lo mismo.
2. Para cada grupo, decime si la persona quiere comprar, comparar o aprender.
3. Decime qué página mía debería responderla. Si no existe, marcá "falta".
4. Ordená los grupos por prioridad: primero los que están cerca de una compra, y los que ya aparecen entre las posiciones 5 y 20 en Search Console.

No inventes volúmenes de búsqueda. Si no tenés el dato, no lo pongas.
```

---

## Paso 3. Auditá tu web

Empezá por la página principal y por las que venden. Usá una IA que pueda abrir páginas web. Si no puede, pegá el texto.

```text
Revisá estas páginas de mi web: [direcciones]
La búsqueda principal que debería responder cada una es: [completar con el Paso 2]

Para cada página revisá:
1. Título: si es único, claro y dice qué ofrezco con las palabras que usa mi cliente.
2. Descripción: si es única y da una razón para entrar.
3. Encabezado principal: si se entiende qué es la página.
4. Contenido: si responde la búsqueda, y qué le falta que solo yo puedo aportar (casos, fotos, precios, proceso, experiencia).
5. Enlaces: si desde otras páginas mías se llega a esta con un texto claro.
6. Imágenes: si tienen un texto alternativo que las describa.

Dame una tabla con: página, problema, cómo está hoy (textual), cómo quedaría, impacto (alto, medio, bajo) y esfuerzo.
Ordenala por mayor impacto y menor esfuerzo.
Si no pudiste ver algo, decilo. No lo supongas.
```

Para la velocidad, pasá tu web por [PageSpeed Insights](https://pagespeed.web.dev/), mirá la pestaña de celulares y pedile a la IA que te explique los tres problemas principales.

---

## Paso 4. Corregí en este orden

1. **Las páginas que venden y no están en Google.** Sin eso, el resto no sirve.
2. **Títulos y descripciones.**
3. **El contenido de las páginas que venden.**
4. **Los enlaces entre tus páginas.**
5. **La velocidad en celulares.**

Un ejemplo de título:

| Antes | Después |
|---|---|
| Servicios · Mi Empresa | Muebles de cocina a medida en Rosario · Mi Empresa |

El primero no dice qué se vende. El segundo usa las palabras con las que busca un cliente.

---

## Paso 5. Creá las páginas que faltan

Hacé **una página por servicio** y **una por cada pregunta importante** que marcaste como "falta". Empezá por dos o tres.

Primero pedile a la IA que te entreviste:

```text
Vas a ayudarme a escribir una página para la búsqueda: [completar].
Antes de escribir, haceme 8 preguntas, de a una, para obtener lo que solo yo sé: casos reales, precios o rangos, cómo trabajo, errores comunes, plazos y dudas de mis clientes.

Con mis respuestas, escribí la página:
- La respuesta principal va en el primer párrafo.
- Un título, una descripción y subtítulos claros.
- Usá solo mis datos. Si falta algo, dejalo entre [corchetes].
- Sin relleno y sin repetir palabras clave.
- Al final, sugerime desde qué páginas mías enlazarla.
```

Revisá cada dato antes de publicar. Lo que diferencia a tu página es la información que nadie más tiene.

---

## Paso 6. Medí una vez por mes

Google dice que algunos cambios se notan en horas y otros tardan varios meses. Esperá al menos unas semanas antes de sacar conclusiones.

Anotá qué cambiaste y cuándo. Cada mes, exportá Rendimiento y pegá esto:

```text
Te paso los datos de Search Console de este mes y del anterior, y la lista de cambios que hice con sus fechas.
Decime:
1. Qué búsquedas y páginas subieron o bajaron.
2. Qué páginas aparecen mucho y reciben pocos clics, y qué título probarías en cada una.
3. Los 3 próximos cambios, por prioridad.
Aclarame qué puede deberse a mis cambios y qué no se puede saber con estos datos.
```

---

## Lo que no hace falta

- **Publicar decenas de páginas hechas con IA.** Google permite usar IA, pero trata como spam las páginas en masa que no aportan nada.
- **Repetir palabras clave** o llegar a una cantidad exacta de palabras.
- **Crear un archivo `llms.txt`** para aparecer en las respuestas con IA de Google. Google aclara que no es necesario: vale el mismo SEO de siempre.
- **Pagar por "el primer lugar garantizado".**

---

## Si querés automatizarlo

Con **Claude Code**, que necesita un plan pago de Claude, podés sumar **[claude-seo](https://github.com/AgriciDaniel/claude-seo)**, una herramienta gratuita y de código abierto que recorre tu web y arma un plan de arreglos. Es de un tercero: revisala antes de instalarla. También necesita Python (3.11 a 3.14) y Node.js.

Dentro de Claude Code, ejecutá de a uno:

```text
/plugin marketplace add AgriciDaniel/claude-seo
/plugin install claude-seo@agricidaniel-claude-seo
/seo setup
```

Después:

```text
/seo page https://tuweb.com
/seo audit https://tuweb.com
```

El primero analiza una página. El segundo revisa todo el sitio y consume bastante más de tu plan, así que conviene empezar por el primero.

Si el código de tu web está en tu computadora, abrí Claude Code en esa carpeta y pedile que aplique los arreglos de a uno y te muestre cada cambio antes de publicarlo.

---

## Fuentes

- [Guía de SEO para principiantes, de Google](https://developers.google.com/search/docs/fundamentals/seo-starter-guide?hl=es)
- [Guía de Google para aparecer en sus funciones con IA](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide?hl=es)
- [Políticas de spam de Google](https://developers.google.com/search/docs/essentials/spam-policies?hl=es)
- [Informe de indexación de páginas](https://support.google.com/webmasters/answer/7440203?hl=es)

---

[Anterior: 2. Anuncios](2-anuncios.md) · [Volver al índice](README.md)
