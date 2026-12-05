# 🦈 [4Sigma] · Data Tank Medellín

> ✏️ **Instrucciones:** este README es la cara de su proyecto. Reemplacen todo lo que está entre [corchetes]. Para editar: clic en el lápiz ✏️ arriba a la derecha › escriban › **Commit changes**. Borren este recuadro cuando terminen.

**Encargo:** [Aire]
**Equipo:** [@erikaarenas-hue (Capitán del repo) · @mariaassis01 (Domador de la IA) · @paulacerpa (Analista) · @andres-dstos (Anfitrión)]
**Taller:** Data Tank · EstudIA · Universidad EAFIT · 5 de diciembre de 2026

## ❓ La pregunta
[¿Se puede predecir un día con aire malo en el Valle de Aburrá a partir de los días anteriores?]

## 💡 El hallazgo
[Si ayer una estación superó la norma de PM2.5 (37 µg/m³), hoy tiene un **61 %** de probabilidad de volver a superarla; si ayer no la superó, la probabilidad es apenas **1,3 %**: casi **50 veces menos**]

![Nuestro gráfico] 
<img width="609" height="547" alt="313" src="https://github.com/user-attachments/assets/2d6a5bb7-e118-40ae-8256-c9f474bd3b67" />


## 🤖 El modelo
- **Ruta:** [🌱 Semilla (Sheets)]
- **Qué predice:** [el PM2.5 promedio de mañana en la Estación Tráfico Centro (CEN-TRAF), la más contaminada del valle, y si superará la norma de 37 µg/m³.]
- **Con qué pistas:** [El PM2.5 promedio del día anterior en la misma estación. Fórmula: `PM2.5 hoy ≈ 3,2 + 0,83 × PM2.5 ayer]
- **Qué tan bien funciona:** [el PM2.5 promedio de mañana en la Estación Tráfico Centro (CEN-TRAF), la más contaminada del valle, y si superará la norma de 37 µg/m³.]
- **Archivos:** [(https://docs.google.com/spreadsheets/d/1vRxS7e1mLMIvGVeT4zy_s1LTtI0PgvUQtvbXmaafRaQ/edit?usp=drivesdk)`]

## ✅ IA y verificación

- **Lo que hizo Claude:** [explicó las columnas, propuso la pregunta, emparejó cada día con el anterior en las 17 estaciones (5.669 pares), calculó las probabilidades y el gráfico del hallazgo, y calculó en Python la misma línea de tendencia para compararla con la de Sheets, y redactó este README.]
- **Lo que verificamos nosotros:** [abrimos `aire_pm25_diario.csv` en Google Sheets y contamos con `=CONTAR.SI(N:N,"SI")` los días-estación que superan la norma: 180 de 5.832, la misma cifra que usó Claude.]

## 📣 Nuestra recomendación
[¿Qué debería hacer la ciudad con este hallazgo?
La ciudad debería activar alertas desde el **primer día** que una estación supere la norma, no esperar a varios días seguidos: lo más probable es que el siguiente también sea malo. Además, 171 de los 180 días malos (95 %) cayeron entre febrero y abril, así que esa temporada necesita vigilancia reforzada.]

## 🧠 Lo que aprendimos
[El aire de hoy se parece mucho al de ayer: con una sola pista y una fórmula de Sheets ya se puede hacer una alerta útil. Para predecir también el *primer* día malo de un episodio harían falta más pistas, como el clima.]

---
**Datos:** ver [`datos/README.md`](datos/README.md) para las fuentes y licencias.
