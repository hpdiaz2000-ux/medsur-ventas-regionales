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

## Cómo lo construimos

🧭 **[Abrir el mapa de linaje interactivo](https://hpdiaz2000-ux.github.io/medsur-ventas-regionales/)**: haz clic en cualquier visual y se ilumina su camino desde las tablas, con la explicación en palabras simples (sin fórmulas).

**En cifras:** 18 tablas · 158 medidas · 33 visuales y controles · 3 páginas.

### 1. Primero el diseño
Antes de abrir Power BI se diseñó un prototipo en HTML con el resultado esperado: qué pregunta responde cada página, qué tarjetas van arriba y qué colores se usan. Ese prototipo fue la vara para decir "quedó listo".

### 2. El modelo: un esquema estrella
- **5 tablas de hechos:** Pedidos (una fila por línea de pedido, con montos, estados y fechas), Cotizaciones, Notas de crédito, Gastos y Metas.
- **6 dimensiones:** Calendario, Clientes, Productos, Vendedores, Países y Canales. Todas filtran a las tablas de hechos en una sola dirección.
- **Dos fechas en Pedidos:** la de pedido (relación activa) y la de factura (relación inactiva). Las medidas de facturación activan la segunda solo cuando la necesitan.
- **Tablas auxiliares** para lo que un gráfico común no trae: las 6 etapas del flujo de la plata, las 10 etapas del estado de resultados, los conceptos de gasto, la lista fija de categorías y el tema claro u oscuro.

### 3. Las medidas, en tres capas
1. **Cálculo** (carpetas *Ventas, Flujo de la plata, Operación, Producto y cliente, Rentabilidad*): sumar, dividir y comparar con el año anterior. Todas las comparaciones usan la **misma fecha de corte**, para que el año anterior no tenga ventaja por tener el mes completo.
2. **Presentación** (*Textos*): convierten números en lo que se lee en pantalla, como "US$ 8,8 M · 98 % de lo entregado", flechas ▲▼ y colores de semáforo.
3. **Tema** (*Tema*): cinco medidas de color que devuelven un valor para modo claro y otro para oscuro.

Ejemplo de camino, *Notas de crédito por motivo*: la tabla **NotasCredito** → la medida **Notas de crédito** (suma) → **Etiqueta NC Motivo** (arma "US$ 9,2 k") y **Eje Max NC** (alarga la escala para que la etiqueta quepa) → el gráfico de barras.

### 4. Trucos que vale la pena copiar
- **Un gráfico de barras convertido en embudo:** una tabla de etapas más una medida con `SWITCH` que devuelve el monto de cada etapa.
- **Cascada con gráfico combinado:** una serie invisible levanta cada barra y las etiquetas van en líneas invisibles, para que no se corten.
- **Color por categoría donde Power BI no lo permite:** una serie por categoría, cada una con su color fijo; solo la elegida trae datos.
- **Etiquetas que nunca se salen del gráfico:** una medida de "eje máximo" agranda la escala un 80 %.
- **Valor solo al final de la línea:** una medida detecta el último mes con venta y escribe el porcentaje solo ahí.

### 5. Lecciones aprendidas
- Los visuales personalizados son flexibles, pero cada uno arranca su motor al cambiar de página. Pasar a nativos dejó dos de las tres páginas cargando al instante.
- Antes de culpar al tablero, mide en otro equipo: en un PC más nuevo la página más pesada carga en unos 2 segundos.
- Los marcadores guardan **todo** el estado. Si un texto desaparece en un modo, casi siempre el filtro de tema quedó guardado al revés.
- Los botones de segmentación tienen estados por separado (seleccionado, al pasar el mouse, presionado); hay que formatear cada combinación.

### Herramientas
Power BI Desktop (Power Query, DAX), visuales nativos, Deneb (Vega-Lite) y el servicio Power BI con *Publicar en la web*.

## Próximos pasos (v2.0)

- Selector "hasta mes" para comparar períodos acumulados.
- Franja para elegir el período en *Venta en el tiempo*.
- Resumen del centro del anillo cuando se eligen varias categorías.
- Versión por roles con RLS.

---

**Autor:** Héctor Díaz · IT Business Partner · Power BI
