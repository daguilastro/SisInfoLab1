# Comparación de Experiencia: Power BI vs Tableau Public Online

## ✅ Power BI
En Power BI logré construir de manera efectiva varios indicadores y visualizaciones:

- **Medidas DAX**
  - `VentasNetas` = cálculo de ventas netas considerando cantidad, precio unitario y descuento.
  - `% Cumplimiento de Meta` = comparación entre ventas netas y la meta mensual (`SELECTEDVALUE(meta_ventas)`).
- **Relaciones**
  - Relacioné la tabla de ventas (`ventas_techstore`) con la tabla de metas mensuales (`metas_mensuales`) usando el campo de **Mes**.
- **Visualizaciones**
  - **Cards/KPIs** para mostrar el % de cumplimiento de metas.
  - **Gráficos de barras** para ver los top 10 productos más vendidos.
  - **Gráficos de líneas** por fecha y ventas netas, con filtro de mes interactivo.

👉 En Power BI todo funcionó de forma bastante intuitiva: las medidas, las relaciones y los filtros se comportaron como esperaba.

---

## 🟡 Tableau Public Online
En Tableau intenté reproducir las mismas métricas y gráficos:

- **Campos calculados**
  - `Ventas Netas` con `SUM([Cantidad] * [Precio Unitario] * (1 - ZN([Descuento])))`.
  - Conversión de fechas con `DATE([Fecha])` para graficar series temporales.
- **Gráficos**
  - Gráfico de líneas de ventas netas por fecha (funcionó bien al usar fechas continuas).
  - Gráfico de pastel por categorías de productos (se logró ajustar tamaño y etiquetas).
  - Gráfico de barras top 10 productos (aplicando filtro "Top N").
- **Filtros**
  - Aprendí a cambiar filtros de sliders a listas/dropdowns usando campos discretos.

⚠️ **Limitación encontrada:**  
No logré visualizar el **mapa con burbujas** de ventas por ciudad.  
Probablemente se deba a restricciones o limitaciones de la **versión online (Tableau Public Web)**, ya que en Tableau Desktop sí existe el menú completo de **Map → Edit Locations…** para resolver ubicaciones no reconocidas.

---

## 📊 Conclusión personal
- **Power BI** me resultó más sencillo y directo para construir indicadores, manejar relaciones entre tablas y crear filtros interactivos.  
- **Tableau Public Online** es potente en visualización, pero la versión web me limitó al intentar mapas geográficos y trabajar con roles geográficos de ciudad.  
- **Preferencia:** me inclino por **Power BI** porque pude completar el flujo completo (medidas, relaciones, KPIs y gráficos) sin trabas técnicas, mientras que en Tableau quedé bloqueado en el mapa debido a la plataforma online.

---