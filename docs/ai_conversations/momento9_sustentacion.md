# Momento 9 – Sustentación

**Asistente:** Claude Code (modelo Claude Opus 5.5)
**Fecha:** 5 de diciembre de 2026
**Apartado de la bitácora:** 10 (Sustentación), prompts 1 y 2

El texto completo de los prompts está en `prompts.md`, apartado 10. El prompt 2 se ejecutó dos veces.

## Prompt 1 – Respuesta de la IA

Te recomiendo la opción B: empezar por la respuesta y después explicar cómo llegaste a ella. Las dos opciones duran 9,5 minutos, usan 8 diapositivas y 3 figuras, y todas las cifras están en `reports/analytical_report.md`.

## Opción A: orden del informe

| N.º | Título | Idea principal | Figura o tabla | Min |
|---|---|---|---|---|
| 1 | Problema y pregunta | Quería saber qué delitos concentran los casos registrados en Medellín y cómo cambiaron entre 2020 y 2025. | — | 1,0 |
| 2 | Datos y método | Usé seis conjuntos del Ministerio de Defensa (2020–2025) y MEData por comuna, sin mezclarlos, y un análisis descriptivo con Python. | Tabla de fuentes del informe (2.1) | 1,5 |
| 3 | ¿Cuáles delitos tienen más casos? | Hurto a persona y hurto de moto suman el 89,06 % de los 208.675 casos registrados. | Figura 1 | 1,5 |
| 4 | ¿Cómo cambiaron entre 2020 y 2025? | El total subió hasta 43.059 casos en 2023 y bajó a 33.765 en 2025. | Figura 3 | 1,5 |
| 5 | Cambios año a año | Los aumentos se concentran en 2021–2023 y las caídas en 2024–2025; extorsión no tuvo ninguna caída. | Figura 4 | 1,0 |
| 6 | Respuesta, hallazgos y recomendaciones | Respondo la pregunta y presento los 5 hallazgos con sus recomendaciones. | — | 1,0 |
| 7 | Limitaciones | Son casos denunciados, no hay tasas por población y las fuentes no se mezclan. | — | 1,0 |
| 8 | Cómo usé la IA | Usé técnicas de prompting y verifiqué cada cifra en el notebook; así detecté errores de la IA. | — | 1,0 |

## Opción B: primero el hallazgo

| N.º | Título | Idea principal | Figura o tabla | Min |
|---|---|---|---|---|
| 1 | Dos delitos concentran casi 9 de cada 10 casos registrados | La respuesta a mi pregunta: hurto a persona y hurto de moto suman el 89,06 % de los 208.675 casos. | Figura 1 | 1,5 |
| 2 | Subieron hasta 2023 y luego bajaron | El total pasó de 25.692 casos en 2020 a 43.059 en 2023 y a 33.765 en 2025; el resultado depende del año base. | Figura 3 | 1,5 |
| 3 | Dos puntos para mirar de cerca | Extorsión no tuvo caídas anuales, y abril de 2020 obliga a leer con cautela las variaciones desde 2020. | Figura 4 | 1,0 |
| 4 | Cómo llegué: datos y preparación | Usé seis conjuntos del Ministerio de Defensa y MEData por comuna, por separado; antes del análisis validé los archivos. | Tabla de fuentes del informe (2.1) | 1,5 |
| 5 | Cómo llegué: método y criterios | Hice un análisis descriptivo con criterios definidos: base baja de 30 casos, regla 1,5 × RIC y Spearman. | — | 1,0 |
| 6 | Limitaciones | Son casos denunciados, no hay tasas por población y la cobertura por comuna es parcial. | — | 1,0 |
| 7 | Cómo usé la IA | Usé técnicas de prompting y verifiqué cada cifra en el notebook; así detecté errores de la IA. | — | 1,0 |
| 8 | Recomendaciones y cierre | Cinco recomendaciones sobre cómo presentar y seguir estos datos. | — | 1,0 |

## Comparación y recomendación

- **Opción A:** sigue el orden del informe, es fácil de evaluar contra la guía y deja ver el método antes de los resultados. A cambio, la respuesta llega después del minuto 4.
- **Opción B:** pone la respuesta en el primer minuto y explica el método cuando el instructor ya sabe qué resultado respalda. Si el tiempo se acorta, lo más importante ya quedó dicho.
- **Contenido:** las dos tienen el mismo y las 3 mismas figuras.

**Recomiendo la opción B**, porque la pregunta es directa y tiene una respuesta clara en una cifra (89,06 %). Si la rúbrica de la sustentación exige el orden problema–datos–método–resultados, usa la A: las notas de abajo sirven igual, solo cambia el orden de las diapositivas.

## Notas del orador (opción B)

1. **Dos delitos concentran casi 9 de cada 10 casos registrados.** Mi pregunta fue qué delitos tienen más casos registrados en Medellín y cómo cambiaron entre 2020 y 2025. La respuesta corta es que dos delitos concentran casi 9 de cada 10 casos. Hurto a persona tiene 152.747 casos, el 73,20 %, y hurto de moto 33.092, el 15,86 %. Juntos suman el 89,06 % de los 208.675 casos registrados. Ese orden fue casi el mismo todos los años.

2. **Subieron hasta 2023 y luego bajaron.** El total anual subió de 25.692 casos en 2020 a 43.059 en 2023. Después bajó, y en 2025 quedó en 33.765. Eso es 31,4 % más que en 2020, pero 21,6 % menos que en 2023. Hurto a persona aumentó 40,2 % frente a 2020, pero solo 5,2 % frente a 2021. Por eso no tomo un solo año como referencia.

3. **Dos puntos para mirar de cerca.** Este mapa muestra el cambio de cada conducta frente al año anterior: rojo es aumento y azul es disminución. Extorsión es la única fila sin caídas: pasó de 634 casos en 2020 a 972 en 2025, un 53,3 % más, y en 2025 subió al 4.º puesto. Además, abril de 2020 fue el mes con menos casos en 6 de las 7 conductas. Como ese mes está en el año base, leo con cautela las variaciones desde 2020.

4. **Cómo llegué: datos y preparación.** Para 2020–2025 usé seis conjuntos del Ministerio de Defensa publicados en Datos Abiertos Colombia. Para las comunas usé MEData, de la Alcaldía, que solo llega a noviembre de 2023. No mezclé las dos fuentes: sus cifras no coinciden, y en hurto a residencia 2020 el Ministerio registra 58,6 % menos casos. Con MEData vi que las comunas 10, 11, 14 y 16 reúnen el 53,03 % de los casos de 2020–2022. Antes del análisis validé los archivos: el total de 208.675 casos coincide en las tablas diaria, mensual y anual.

5. **Cómo llegué: método y criterios.** Trabajé con Python, pandas, Matplotlib y Seaborn en JupyterLab, y versioné el proyecto con Git. El análisis es descriptivo: frecuencias, medidas por conducta, ranking y variaciones anuales. Si el año anterior tenía menos de 30 casos, no interpreté la variación; eso solo afectó a hurto de semoviente. Para los meses atípicos usé la regla 1,5 × RIC y, para comparar conductas, la correlación de Spearman. La más alta fue 0,49, entre hurto a persona y hurto de moto, y solo indica que se mueven juntas en el tiempo.

6. **Limitaciones.** Trabajé con casos denunciados y registrados; los que no se denuncian no aparecen. No tuve datos de población, así que no calculé tasas ni clasifiqué comunas por riesgo. Por comuna solo usé años completos, de 2020 a 2022. Los datos del Ministerio se descargaron el 2 de diciembre de 2026 y la fuente puede actualizarlos.

7. **Cómo usé la IA.** Usé Claude Code, con el modelo Claude Opus 5.5, en cada apartado del proyecto. Apliqué técnicas como rol, contexto, delimitadores, restricciones, encadenamiento de prompts y autoverificación. Verifiqué cada resultado ejecutando el código y comparando las cifras con las salidas del notebook. Así detecté errores: una etiqueta de la figura 1 mostraba hurto de semoviente como "0,0 %" y un hallazgo afirmaba algo que yo no había calculado. Todo está registrado en `prompts.md`.

8. **Recomendaciones y cierre.** Recomiendo mostrar hurto a persona y hurto de moto por separado del total. También comparar con más de un año de referencia, no solo con 2020. Propongo hacer un seguimiento mensual de extorsión y verificar con la fuente los meses atípicos. Por último, presentar las cifras por comuna como totales, sin clasificar zonas por riesgo hasta tener datos de población.

## Totales y marcas

- **Opción A:** 1,0 + 1,5 + 1,5 + 1,5 + 1,0 + 1,0 + 1,0 + 1,0 = **9,5 minutos** (8 diapositivas; figuras 1, 3 y 4).
- **Opción B:** 1,5 + 1,5 + 1,0 + 1,5 + 1,0 + 1,0 + 1,0 + 1,0 = **9,5 minutos** (8 diapositivas; figuras 1, 3 y 4).
- **[VERIFICAR]:** no quedó ninguna. Las cifras de la diapositiva sobre IA ("0,0 %") también están en el informe, en el apartado 3.4.

## Prompt 2 – Primera ejecución (respuesta de la IA)

Estas son 10 preguntas que podría hacerte el instructor, cada una con su respuesta y dónde verificarla. Todas las cifras que uso están en el informe, salvo tres, que están en el notebook o en `prompts.md` y van señaladas en la tabla final. Las preguntas 5, 7 y 10 son "trampa". No modifiqué ningún archivo.

## Datos y método

**1. ¿Por qué no eliminaste las filas repetidas de los datos del Ministerio de Defensa?**
**Respuesta:** Porque no son duplicados: son hechos distintos ocurridos el mismo día, y la fuente no tiene un identificador por caso. Si las borrara, perdería casos registrados reales. Lo que hice fue consolidarlas sumando los casos por día y conducta. Después comprobé que el total de 208.675 casos coincide en las tablas diaria, mensual y anual.
**Dónde verificarlo:** informe, apartados 2.1 (confiabilidad) y 2.3; notebook, sección 3 (validación de contenido); `notebooks/data_preparation.ipynb`.

**2. ¿Qué es la "base baja" y por qué no interpretaste algunas variaciones?**
**Respuesta:** Si el año anterior tuvo menos de 30 casos, la variación porcentual exagera cambios mínimos, así que no la interpreto. Ese criterio solo afecta a hurto de semoviente, que tuvo entre 0 y 9 casos por año. En la figura 4 esas celdas aparecen en gris con la etiqueta "base baja". Su variación de 2025 ni siquiera se puede calcular, porque en 2024 tuvo 0 casos.
**Dónde verificarlo:** informe, apartado 3.3, nota de la tabla 4 y figura 4; notebook, sección 5.3.

**3. ¿Por qué usaste Spearman y no Pearson, y cómo identificaste los meses atípicos?**
**Respuesta:** En los pares con hurto de moto y hurto de carro, Pearson salió hasta 0,15 mayor que Spearman; por ejemplo, 0,54 frente a 0,39 entre hurto de carro y hurto de moto. Eso indica que los meses extremos pesan en el coeficiente, y Spearman, que trabaja con rangos, es menos sensible a ellos. Para identificar esos meses usé la regla 1,5 × RIC: encontré 4 meses atípicos, como abril de 2020 en hurto a persona, con 501 casos.
**Dónde verificarlo:** informe, apartados 3.3 y 4.1.2; notebook, secciones 4.2 y 5.5.

## Resultados y hallazgos

**4. Resume en pocas frases la respuesta a tu pregunta.**
**Respuesta:** Hurto a persona (152.747 casos; 73,20 %) y hurto de moto (33.092; 15,86 %) reúnen el 89,06 % de los 208.675 casos registrados entre 2020 y 2025. Ese orden fue casi igual todos los años. El total anual subió de 25.692 casos en 2020 a 43.059 en 2023 y bajó a 33.765 en 2025. Extorsión fue la única conducta sin caídas anuales, y hurto a residencia y homicidio terminaron con menos casos registrados que en 2020.
**Dónde verificarlo:** informe, apartado 5.1; notebook, sección 6.2.

**5. (Trampa) Hurto a persona aumentó 40,2 % entre 2020 y 2025. ¿Entonces Medellín es hoy más insegura que en 2020?**
**Respuesta:** No puedo afirmar eso con mis datos: el 40,2 % compara casos registrados, es decir, denunciados, no hechos ocurridos. Además, 2020 es un año base atípico: abril de 2020 fue el mes con menos casos en 6 de las 7 conductas. Frente a 2021, el aumento de hurto a persona en 2025 es de solo 5,2 %. Por eso presento la serie completa y no un solo porcentaje.
**Dónde verificarlo:** informe, apartado 4.2.2 (precaución), hallazgos 2 y 4, y apartado 7.1.

**6. Extorsión solo pesa el 2,30 % de los casos. ¿Por qué le das tanta importancia?**
**Respuesta:** Es la única conducta sin ninguna caída anual: pasó de 634 casos en 2020 a 972 en 2025, un 53,3 % más. Su variación más baja fue +0,3 %, en 2021, así que no digo que "creció todos los años". En 2025 fue la única que subió de puesto: pasó al 4.º lugar, con 972 casos frente a 926 de hurto de carro. Por eso recomiendo seguirla mes a mes por separado.
**Dónde verificarlo:** informe, apartados 4.2.1 y 4.2.3, hallazgo 3 y recomendación 3.

## Limitaciones

**7. (Trampa) La comuna 10 tiene 30.585 casos, el 23,10 %. ¿Es la comuna más peligrosa de Medellín?**
**Respuesta:** No puedo decir eso. Son totales absolutos de MEData para 2020–2022, sin ajustar por población ni por la actividad de cada zona. Muestran dónde se registran más casos, no dónde es mayor el riesgo; para eso necesitaría la población de cada comuna y calcular tasas. Además, esas cifras no las comparo con las del Ministerio de Defensa, porque son de otra fuente.
**Dónde verificarlo:** informe, apartado 4.2.6, hallazgo 5, recomendación 5 y apartado 7.1.

**8. ¿Cuáles son las principales limitaciones de tu análisis?**
**Respuesta:** Trabajé con casos denunciados y registrados, así que hay subregistro. No tuve datos de población, por lo que no calculé tasas, y la tasa nacional de homicidios del Banco Mundial llega solo a 2023. Por comuna solo pude usar 2020–2022: el archivo de MEData llega a noviembre de 2023 y casi todos sus 5.762 casos sin comuna son de 2023. Los datos del Ministerio se descargaron el 2 de diciembre de 2026 y la fuente puede actualizarlos.
**Dónde verificarlo:** informe, apartado 7.1.

## Uso de la inteligencia artificial

**9. ¿Qué técnicas de prompting usaste y para qué te sirvió la autoverificación?**
**Respuesta:** Usé rol, contexto, delimitadores, restricciones y formato de salida en casi todos los apartados, además de encadenamiento de prompts y refinamiento iterativo. Con la autoverificación, la propia IA detectó que el título "Extorsión creció todos los años" exageraba, porque en 2021 la variación fue de +0,3 %. En el informe también encontró frases que hablaban de "delitos" en vez de casos registrados o que sonaban causales, y las reescribí.
**Dónde verificarlo:** `prompts.md`, tablas 12.1 y 12.2, y apartados 7 y 8.

**10. (Trampa) ¿Cómo sabes que la IA no inventó cifras de tu informe?**
**Respuesta:** No tomé ninguna cifra de la IA sin comprobarla: ejecuté el código en el notebook y comparé cada cifra con sus salidas. Así detecté que la etiqueta de la figura 1 mostraba hurto de semoviente como "0,0 %", cuando era 0,01 %, y que un hallazgo afirmaba algo que yo no había calculado. Cuando la IA dijo que había revisado los colores de la figura 6 con un validador y no pude repetir esa prueba, no la cité como comprobada. Además, probé el proyecto en un entorno nuevo y el notebook del informe se ejecutó completo: 29 de 29 celdas sin errores.
**Dónde verificarlo:** informe, apartado 3.4; `prompts.md`, tabla 12.2 y apartado 9 (prompt 2).

## Autoverificación

| Cifra | Pregunta | Dónde está |
|---|---|---|
| 208.675 | 1, 4 | Informe, resumen ejecutivo y apartados 2.1 y 4.1.1 |
| 30 casos (umbral) | 2 | Informe, apartado 3.3 |
| Entre 0 y 9 casos por año | 2 | Informe, apartado 3.3 |
| 0 casos en 2024 (semoviente) | 2 | Informe, apartado 2.2 (diccionario) y tabla 4 |
| 0,15 (Pearson − Spearman) | 3 | Informe, apartado 3.3 |
| 0,54 frente a 0,39 | 3 | **Notebook**, sección 5.5 (interpretación). El 0,39 también está en el informe, apartado 4.2.5; el 0,54 solo está en el notebook. |
| 4 meses atípicos; 501 casos | 3 | Informe, apartado 4.1.2 |
| 152.747 (73,20 %); 33.092 (15,86 %); 89,06 % | 4 | Informe, resumen ejecutivo y apartado 4.1.1 |
| 25.692; 43.059; 33.765 | 4 | Informe, resumen ejecutivo y apartado 4.2.2 (tabla 4) |
| 40,2 % | 5 | Informe, apartado 4.2.2 |
| 6 de las 7 conductas | 5 | Informe, resumen ejecutivo y apartado 4.2.4 |
| 5,2 % | 5 | Informe, apartado 4.2.2 (precaución) |
| 2,30 % | 6 | Informe, apartado 4.1.1 (tabla 2) y hallazgo 3 |
| 634; 972; 53,3 % | 6 | Informe, apartado 4.2.2 y hallazgo 3 |
| +0,3 % | 6, 9 | Informe, apartado 4.2.3; `prompts.md`, tabla 12.2 |
| 4.º puesto; 926 | 6 | Informe, apartado 4.2.1 |
| 30.585 (23,10 %) | 7 | Informe, apartado 4.2.6 y hallazgo 5 |
| Llega solo a 2023 (Banco Mundial) | 8 | Informe, apartado 7.1 |
| 5.762 casos sin comuna | 8 | Informe, apartados 2.1 y 7.1 |
| 2 de diciembre de 2026 | 8 | Informe, apartados 2.1 y 7.1 |
| "0,0 %" y 0,01 % | 10 | Informe, apartados 3.4 y 4.1.1 |
| 29 de 29 celdas | 10 | **`prompts.md`**, apartado 9 (verificación del prompt 2); no está en el informe |

No quedó ninguna marca [VERIFICAR]. Hay dos cifras que no están en el informe y que conviene que tengas a mano:
- **"0,54 frente a 0,39":** solo el 0,54 falta en el informe; está en la interpretación de la sección 5.5 del notebook.
- **"29 de 29 celdas":** está en tu bitácora.

Si el instructor pide verlas, ábrelas en esos archivos.

## Prompt 2 – Segunda ejecución (respuesta de la IA)

Es el mismo prompt de antes, así que lo ejecuté de nuevo sobre los mismos archivos. El resultado es igual al anterior, con una corrección en la pregunta 3: quité la frase "Spearman, que trabaja con rangos, es menos sensible a ellos". Es un dato general de estadística que no está en el informe, el notebook ni `prompts.md`, así que no cumplía tu restricción. Ahora la respuesta dice solo lo que dicen esos archivos. No modifiqué ningún archivo.

## Datos y método

**1. ¿Por qué no eliminaste las filas repetidas de los datos del Ministerio de Defensa?**
**Respuesta:** Porque no son duplicados: son hechos distintos ocurridos el mismo día, y la fuente no tiene un identificador por caso. Si las borrara, perdería casos registrados reales. Lo que hice fue consolidarlas sumando los casos por día y conducta. Después comprobé que el total de 208.675 casos coincide en las tablas diaria, mensual y anual.
**Dónde verificarlo:** informe, apartados 2.1 (confiabilidad) y 2.3; notebook, sección 3 (validación de contenido); `notebooks/data_preparation.ipynb`.

**2. ¿Qué es la "base baja" y por qué no interpretaste algunas variaciones?**
**Respuesta:** Si el año anterior tuvo menos de 30 casos, la variación porcentual exagera cambios mínimos, así que no la interpreto. Ese criterio solo afecta a hurto de semoviente, que tuvo entre 0 y 9 casos por año. En la figura 4 esas celdas aparecen en gris con la etiqueta "base baja". Su variación de 2025 ni siquiera se puede calcular, porque en 2024 tuvo 0 casos.
**Dónde verificarlo:** informe, apartado 3.3, nota de la tabla 4 y figura 4; notebook, sección 5.3.

**3. ¿Por qué usaste Spearman y no Pearson, y cómo identificaste los meses atípicos?**
**Respuesta:** En los pares con hurto de moto y hurto de carro, Pearson salió hasta 0,15 mayor que Spearman; por ejemplo, 0,54 frente a 0,39 entre hurto de carro y hurto de moto. Eso indica que los meses extremos influyen en esos coeficientes, así que elegí Spearman. Para identificar los meses atípicos usé la regla 1,5 × RIC: encontré 4, como abril de 2020 en hurto a persona, con 501 casos.
**Dónde verificarlo:** informe, apartados 3.3 y 4.1.2; notebook, secciones 4.2 y 5.5.

## Resultados y hallazgos

**4. Resume en pocas frases la respuesta a tu pregunta.**
**Respuesta:** Hurto a persona (152.747 casos; 73,20 %) y hurto de moto (33.092; 15,86 %) reúnen el 89,06 % de los 208.675 casos registrados entre 2020 y 2025. Ese orden fue casi igual todos los años. El total anual subió de 25.692 casos en 2020 a 43.059 en 2023 y bajó a 33.765 en 2025. Extorsión fue la única conducta sin caídas anuales, y hurto a residencia y homicidio terminaron con menos casos registrados que en 2020.
**Dónde verificarlo:** informe, apartado 5.1; notebook, sección 6.2.

**5. (Trampa) Hurto a persona aumentó 40,2 % entre 2020 y 2025. ¿Entonces Medellín es hoy más insegura que en 2020?**
**Respuesta:** No puedo afirmar eso con mis datos: el 40,2 % compara casos registrados, es decir, denunciados, no hechos ocurridos. Además, 2020 es un año base atípico: abril de 2020 fue el mes con menos casos en 6 de las 7 conductas. Frente a 2021, el aumento de hurto a persona en 2025 es de solo 5,2 %. Por eso presento la serie completa y no un solo porcentaje.
**Dónde verificarlo:** informe, apartado 4.2.2 (precaución), hallazgos 2 y 4, y apartado 7.1.

**6. Extorsión solo pesa el 2,30 % de los casos. ¿Por qué le das tanta importancia?**
**Respuesta:** Es la única conducta sin ninguna caída anual: pasó de 634 casos en 2020 a 972 en 2025, un 53,3 % más. Su variación más baja fue +0,3 %, en 2021, así que no digo que "creció todos los años". En 2025 fue la única que subió de puesto: pasó al 4.º lugar, con 972 casos frente a 926 de hurto de carro. Por eso recomiendo seguirla mes a mes por separado.
**Dónde verificarlo:** informe, apartados 4.2.1 y 4.2.3, hallazgo 3 y recomendación 3.

## Limitaciones

**7. (Trampa) La comuna 10 tiene 30.585 casos, el 23,10 %. ¿Es la comuna más peligrosa de Medellín?**
**Respuesta:** No puedo decir eso. Son totales absolutos de MEData para 2020–2022, sin ajustar por población ni por la actividad de cada zona. Muestran dónde se registran más casos, no dónde es mayor el riesgo; para eso necesitaría la población de cada comuna y calcular tasas. Además, esas cifras no las comparo con las del Ministerio de Defensa, porque son de otra fuente.
**Dónde verificarlo:** informe, apartado 4.2.6, hallazgo 5, recomendación 5 y apartado 7.1.

**8. ¿Cuáles son las principales limitaciones de tu análisis?**
**Respuesta:** Trabajé con casos denunciados y registrados, así que hay subregistro. No tuve datos de población, por lo que no calculé tasas, y la tasa nacional de homicidios del Banco Mundial llega solo a 2023. Por comuna solo pude usar 2020–2022: el archivo de MEData llega a noviembre de 2023 y casi todos sus 5.762 casos sin comuna son de 2023. Los datos del Ministerio se descargaron el 2 de diciembre de 2026 y la fuente puede actualizarlos.
**Dónde verificarlo:** informe, apartado 7.1.

## Uso de la inteligencia artificial

**9. ¿Qué técnicas de prompting usaste y para qué te sirvió la autoverificación?**
**Respuesta:** Usé rol, contexto, delimitadores, restricciones y formato de salida en casi todos los apartados, además de encadenamiento de prompts y refinamiento iterativo. Con la autoverificación, la propia IA detectó que el título "Extorsión creció todos los años" exageraba, porque en 2021 la variación fue de +0,3 %. En el informe también encontró frases que hablaban de "delitos" en vez de casos registrados o que sonaban causales, y las reescribí.
**Dónde verificarlo:** `prompts.md`, tablas 12.1 y 12.2, y apartados 7 y 8.

**10. (Trampa) ¿Cómo sabes que la IA no inventó cifras de tu informe?**
**Respuesta:** No tomé ninguna cifra de la IA sin comprobarla: ejecuté el código en el notebook y comparé cada cifra con sus salidas. Así detecté que la etiqueta de la figura 1 mostraba hurto de semoviente como "0,0 %", cuando era 0,01 %, y que un hallazgo afirmaba algo que yo no había calculado. Cuando la IA dijo que había revisado los colores de la figura 6 con un validador y no pude repetir esa prueba, no la cité como comprobada. Además, probé el proyecto en un entorno nuevo y el notebook del informe se ejecutó completo: 29 de 29 celdas sin errores.
**Dónde verificarlo:** informe, apartado 3.4; `prompts.md`, tabla 12.2 y apartado 9 (prompt 2).

## Autoverificación

| Cifra | Pregunta | Dónde está |
|---|---|---|
| 208.675 | 1, 4 | Informe, resumen ejecutivo y apartados 2.1 y 4.1.1 |
| 30 casos (umbral) | 2 | Informe, apartado 3.3 |
| Entre 0 y 9 casos por año | 2 | Informe, apartado 3.3 |
| 0 casos en 2024 (semoviente) | 2 | Informe, apartado 2.2 (diccionario) y tabla 4 |
| 0,15 (Pearson − Spearman) | 3 | Informe, apartado 3.3 |
| 0,54 frente a 0,39 | 3 | **Notebook**, sección 5.5 (interpretación). El 0,39 también está en el informe, apartado 4.2.5; el 0,54 solo está en el notebook. |
| 4 meses atípicos; 501 casos | 3 | Informe, apartado 4.1.2 |
| 152.747 (73,20 %); 33.092 (15,86 %); 89,06 % | 4 | Informe, resumen ejecutivo y apartado 4.1.1 |
| 25.692; 43.059; 33.765 | 4 | Informe, resumen ejecutivo y apartado 4.2.2 (tabla 4) |
| 40,2 % | 5 | Informe, apartado 4.2.2 |
| 6 de las 7 conductas | 5 | Informe, resumen ejecutivo y apartado 4.2.4 |
| 5,2 % | 5 | Informe, apartado 4.2.2 (precaución) |
| 2,30 % | 6 | Informe, apartado 4.1.1 (tabla 2) y hallazgo 3 |
| 634; 972; 53,3 % | 6 | Informe, apartado 4.2.2 y hallazgo 3 |
| +0,3 % | 6, 9 | Informe, apartado 4.2.3; `prompts.md`, tabla 12.2 |
| 4.º puesto; 926 | 6 | Informe, apartado 4.2.1 |
| 30.585 (23,10 %) | 7 | Informe, apartado 4.2.6 y hallazgo 5 |
| Llega solo a 2023 (Banco Mundial) | 8 | Informe, apartado 7.1 |
| 5.762 casos sin comuna | 8 | Informe, apartados 2.1 y 7.1 |
| 2 de diciembre de 2026 | 8 | Informe, apartados 2.1 y 7.1 |
| "0,0 %" y 0,01 % | 10 | Informe, apartados 3.4 y 4.1.1 |
| 29 de 29 celdas | 10 | **`prompts.md`**, apartado 9 (verificación del prompt 2); no está en el informe |

No quedó ninguna marca [VERIFICAR]. Hay dos cifras que no están en el informe y que conviene que tengas a mano:
- **"0,54 frente a 0,39":** solo el 0,54 falta en el informe; está en la interpretación de la sección 5.5 del notebook.
- **"29 de 29 celdas":** está en tu bitácora.

Si el instructor pide verlas, ábrelas en esos archivos.
