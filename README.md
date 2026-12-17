# Búsqueda por producto: buscá productos, no publicaciones

Propuesta conceptual para mejorar la experiencia de compra en Mercado Libre: que la búsqueda muestre primero los **productos distintos** y recién después las **ofertas** de cada vendedor.

**[Ver el prototipo navegable](https://maxchurchbaires.github.io/ML-Productos-agrupados/)**

> Prototipo conceptual independiente, sin relación oficial con Mercado Libre. Las marcas, los modelos, los vendedores y los precios son ficticios.

---

## El problema

Hoy, al buscar algo como "heladera", aparecen cientos de publicaciones. Muchas son del mismo producto, con títulos distintos y precios parecidos, pero no se muestran juntas. Para comparar modelos, quien compra tiene que scrollear entre duplicados y abrir publicación por publicación.

## La propuesta

Invertir el orden de la búsqueda:

1. **Primero, los productos.** Un grupo chico de productos distintos, cada uno con:
   - rango de precios entre todas sus ofertas;
   - opciones de pago, con su rango (por ejemplo, *6 cuotas sin interés de $X a $Y*);
   - colores o variantes disponibles;
   - una descripción unificada, escrita por IA.
2. **Después, las ofertas.** Al entrar a un producto se ven las ofertas de cada vendedor, ordenadas por precio, con envío, reputación y cuotas.

Esto amplía el modelo de **catálogo** que ya existe. La diferencia es que cada publicación nueva se vincula sola con su producto, sin depender de que el vendedor lo elija, y que los resultados de búsqueda arrancan por producto.

## Cómo se vincula una publicación nueva

```text
Publicación nueva
      │
      ▼
¿El código de barras ya está registrado? ── Sí ──▶ Vinculación directa
      │ No
      ▼
Extracción con IA (título, ficha técnica, fotos del producto y del embalaje)
      │
      ▼
Búsqueda de candidatos (embeddings de texto e imagen + reglas por atributo)
      │
      ▼
Decisión según la confianza
```

### 1. Código de barras primero

Al publicar, el vendedor sube una foto del **código de barras** y otra del **embalaje**. Los códigos EAN/GTIN se asignan de forma centralizada, así que dos productos distintos no comparten código. Si el código ya está registrado, la vinculación es directa, aunque el título sea pobre.

- Cada color o variante suele tener su propio código.
- Los códigos nuevos quedan asociados al producto la primera vez que se vinculan, así que la próxima publicación con ese código se vincula directo.
- La foto del embalaje sirve de respaldo y ayuda a detectar códigos copiados de otro producto.

### 2. Extracción de atributos

Si no hay un código conocido, un modelo de lenguaje y visión lee el título, la ficha técnica, las fotos y el texto de la caja, y normaliza los atributos clave: marca, modelo, capacidad, tipo y color.

### 3. Decisión por confianza

| Confianza | Qué pasa |
|---|---|
| Código de barras registrado | Vinculación directa |
| 80 % o más | Se vincula sola. Si el color es nuevo, se suma como variante. |
| Entre 40 % y 79 % | El vendedor confirma con un toque: *"¿Tu producto es este?"* |
| Menos de 40 % | Se crea un producto nuevo con descripción generada por IA. |

*Los umbrales son ilustrativos; en producción se calibrarían por categoría.*

## Beneficios

- **Para quien compra:** menos scroll y menos ruido. Compara modelos de un vistazo y después elige la mejor oferta por precio, envío, cuotas o reputación.
- **Para quien vende:** no hace falta inflar títulos ni duplicar publicaciones para aparecer. Se compite por precio y servicio dentro del producto.
- **Para la plataforma:** un catálogo más limpio y completo, que sirve también para filtros, comparadores y la búsqueda con IA.

## Qué incluye el prototipo

- **Vista "Hoy" y vista "Propuesta":** la misma búsqueda de heladeras, primero como lista de publicaciones y después agrupada por producto.
- **Tarjetas de producto:** rango de precios, cuotas, cantidad de ofertas y colores.
- **Página de producto:** descripción unificada, ficha técnica, resumen de formas de pago y ofertas ordenadas por precio.
- **Simulador:** cargá una publicación nueva (o elegí un caso de ejemplo) y mirá paso a paso cómo se analiza el texto, el código de barras y el embalaje, qué candidatos encuentra y qué decisión toma. Al publicarla, aparece en los resultados.

> El "motor de IA" del prototipo es una simulación por reglas que corre en el navegador, para mostrar el flujo. En producción serían modelos de lenguaje y de visión.

## Cómo verlo en tu computadora

Es un único archivo `index.html`, sin dependencias ni compilación. Abrilo con cualquier navegador.

Para publicarlo con GitHub Pages: subí `index.html` a la raíz del repositorio y en **Settings → Pages** elegí la rama principal como origen.

## Aviso

Esta es una sugerencia sin fines comerciales, compartida para mejorar la experiencia de compra. No es un producto de Mercado Libre ni está afiliada a la empresa. Todos los datos del prototipo son ficticios.
