# MedSur · Tablero de Ventas Regionales (Power BI)

**De la cotización a la factura · Chile, Perú y Argentina · USD**

![Recorrido del tablero MedSur](assets/medsur_demo.gif)

🔗 **[Ver el tablero publicado (interactivo, sin iniciar sesión)](https://app.powerbi.com/view?r=eyJrIjoiYWMxN2EyY2EtYmM2Zi00ZTFjLWEwNGItMDViZWE4M2E3MzYxIiwidCI6ImNjMDA0MzM4LTYyNDItNGIxNy1iNzdkLTc2ZWRlY2Q2ZmVkYyJ9)**

> Caso simulado con **datos 100 % ficticios**. MedSur es una distribuidora inventada de insumos médicos. Ningún nombre, cliente, producto ni cifra corresponde a una empresa real.

---

## ¿Qué es?

Es el tablero comercial de una distribuidora de insumos médicos que opera en tres países. Sigue cada dólar desde que se **cotiza** hasta que se **factura**, y responde tres preguntas de negocio:

1. **¿Vamos a cumplir la meta?**
2. **¿Dónde se nos traba la plata?**
3. **¿Cuánto de lo que vendemos se convierte en utilidad?**

Cada página responde una de esas preguntas.

---

## Las tres páginas

### 1. Resumen Regional: ¿vamos a cumplir y dónde se traba la plata?

| Oscuro | Claro |
|---|---|
| ![Resumen regional, modo oscuro](assets/resumen_oscuro.png) | ![Resumen regional, modo claro](assets/resumen_claro.png) |

- **Tarjetas:** facturado vs. meta, crecimiento vs. año anterior, conversión de cotizaciones, pedidos completos y a tiempo, y retenido por crédito.
- **Flujo de la plata:** de lo cotizado, cuánto se aprobó, cuánto pasó por retención de crédito, cuánto se entregó, cuánto se facturó y cuánto queda neto de notas de crédito. Donde cae la barra, ahí está el problema.
- **Hoy en camino:** la venta que ya existe pero todavía no es factura (en picking, backorder, entrega parcial, retenido por crédito, entregado sin facturar).
- Venta por canal vs. meta, venta por zona y los productos que más quedan en backorder.

### 2. Producto y cliente: ¿qué vendemos, a quién y quién lo vende?

| Oscuro | Claro |
|---|---|
| ![Producto y cliente, modo oscuro](assets/producto_oscuro.png) | ![Producto y cliente, modo claro](assets/producto_claro.png) |

- Ticket promedio, margen bruto, notas de crédito y **días de pedido a factura**: cuántos días pasan en promedio desde que el cliente pide hasta que se le factura. Menos días significa que la plata entra antes.
- **Anillo de categorías y productos:** al tocar una categoría se filtra toda la página y cada visual de ventas toma su color.
- Venta en el tiempo vs. año anterior, detalle por categoría, **clientes que más suben y bajan** (alerta temprana de clientes que se están yendo), notas de crédito por motivo, retenidos por crédito y vendedores.

### 3. Rentabilidad: ¿cuánto se convierte en utilidad?

| Oscuro | Claro |
|---|---|
| ![Rentabilidad, modo oscuro](assets/rentabilidad_oscuro.png) | ![Rentabilidad, modo claro](assets/rentabilidad_claro.png) |

- **Estado de resultados en cascada:** cuánto se come cada costo, desde la venta neta hasta la utilidad.
- Márgenes mes a mes, márgenes por país, gastos e impuestos vs. año anterior y utilidad neta por canal.

---

## Para quién sirve

| Audiencia | Qué obtiene |
|---|---|
| Gerencia general | En 30 segundos sabe si cumple la meta, dónde se traba la plata y cuánto gana. |
| Ventas | Qué categorías, clientes y vendedores empujan o frenan la venta. |
| Operaciones y logística | Qué está en picking, backorder o entrega parcial, y qué productos fallan. |
| Finanzas y crédito | Qué está retenido, cuántas notas de crédito hay y cuánto queda de utilidad. |

En una empresa real no se publicaría abierto: se compartiría como **App de Power BI con audiencias por rol** y **seguridad por filas (RLS)**, para que cada área, país o vendedor vea solo lo suyo. La versión pública es un demo.

---

## Decisiones de diseño

- **Un color, un significado.** El color de cada categoría aparece solo en los visuales de ventas por categoría. El **naranja** significa alerta o costo. Cuando el color codifica otra cosa (por ejemplo, quién liberó un pedido retenido), mantiene sus propios colores.
- **Modo claro y oscuro global.** Un botón ☀/☾ cambia el tema en las tres páginas y conserva los filtros de país, canal y año. Está construido con marcadores y medidas de color que leen el tema activo.
- **Rendimiento antes que adorno.** El prototipo usaba muchos visuales personalizados (Deneb / Vega-Lite). Se reemplazaron por **visuales nativos** porque cargan al instante; solo se mantuvieron dos donde el diseño lo justificaba (el anillo y los clientes que suben y bajan).
- **El prototipo antes que el tablero.** Primero se diseñó un demo en HTML; el tablero de Power BI se construyó para replicarlo.

## Cómo está construido

- **Power BI Desktop:** modelo estrella, Power Query, DAX (medidas organizadas por carpetas: ventas, flujo de la plata, operación, producto y cliente, rentabilidad, textos y tema).
- **Visuales nativos** más dos visuales **Deneb** (Vega-Lite).
- **Publicado** con *Publicar en la web* del servicio Power BI.

## Próximos pasos (v2.0)

- Selector "hasta mes" para comparar períodos acumulados.
- Franja para elegir el período en *Venta en el tiempo*.
- Resumen del centro del anillo cuando se eligen varias categorías.
- Versión por roles con RLS.

---

**Autor:** Héctor Díaz · IT Business Partner · Power BI
