# Desafío HEUMA 2024 · Optimización de Molienda Secundaria
 
**BHP · Equipo CAS de Analítica Avanzada · Consorcio HEUMA (UA · UCN) · Diciembre 2024**
Ingeniería de Ejecución en Minas, Universidad de Antofagasta
 
> 🔒 **Datos confidenciales.** Este repositorio es una vitrina pública del proyecto.
> El notebook y los datos operacionales entregados por BHP **no están publicados**.
> Si quieres revisarlos, [solicita una reunión](mailto:sotelobuguenokenny@gmail.com?subject=Solicitud%20de%20reuni%C3%B3n%20-%20Desaf%C3%ADo%20HEUMA) o escríbeme por [LinkedIn](https://www.linkedin.com/in/klbs/).
 
## Problema
El equipo CAS de Analítica Avanzada de BHP necesitaba un **sistema recomendador para la molienda secundaria**, que mejore la calidad del producto que pasa a la siguiente etapa del proceso (flotación).
El primer paso: un modelo que **prediga la presión de la batería de hidrociclones (BHC)**.
 
**Hipótesis inicial (ingenieros de procesos):** a mayor presión en los ciclones, menor P80; es decir, un producto más fino para flotación.
 
## Proceso analizado
`Stockpile de mineral` → `Molino SAG` → `Molienda secundaria (molino de bolas)` → `Bomba de impulsión` → `Batería de hidrociclones`
 
| Etapa | Ejemplos de variables |
|---|---|
| Mineral | Razón Cu/Fe, caolinita, muscovita, altura del stockpile |
| Molino SAG | Tonelaje, agua y sólidos de alimentación, finos / intermedios / gruesos |
| Molienda secundaria | Potencia del molino, nivel y agua del sumidero |
| Bomba de impulsión | Estado, velocidad y corriente de la bomba |
| Hidrociclones | Presión, mediana PST, ciclones abiertos |
 
## Enfoque (CRISP-DM)
1. **Comprensión del problema** y de las variables del proceso.
2. **Estudio descriptivo:** gráficos, estadísticas y conclusiones.
3. **Modelo de regresión** para predecir la presión de la batería de hidrociclones.
4. **Evaluación** con MAE y R².
5. **Explicación de los regresores** y conclusiones para el recomendador.
6. **Storytelling:** informe final en Jupyter Notebook.
 
## Herramientas
`Python` · `Google Colab` · `Jupyter Notebook` · `Excel` · `Modelos de regresión` · `CRISP-DM` · `MAE · R²`
 
---
Kenny Bugueño Sotelo · [Portafolio](https://kennylincoln.github.io/) · [LinkedIn](https://www.linkedin.com/in/klbs/)
 
