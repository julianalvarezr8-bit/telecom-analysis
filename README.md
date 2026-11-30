# telecom-analysis
sprint7-final-project
Análisis ejecutivo
⚠️ Problemas detectados en los datos

Valores nulos por diferencias naturales de interacción (usage): Se identificaron nulos en duration (22,076 valores en registros de tipo texto) y en length (17,896 valores en registros de tipo llamada). Estos no representan errores ni datos faltantes, sino diferencias lógicas y esperadas según la naturaleza del servicio (call o text), por lo que se recomendó conservarlos intactos sin requerir eliminación.
Valores faltantes en columnas de usuarios (users): En la columna city, los nulos permitieron recuperar información clave de ubicación sin descartar una muestra valiosa, alineando procesos con el área responsable. En la columna churn_date, el alto volumen de vacíos refleja principalmente a usuarios activos y no retirados, por lo que intentar reconstruirla artificialmente habría sesgado el análisis. En la columna date de la tabla usage, al tratarse de un porcentaje mínimo de vacíos, su imputación garantizó la precisión y continuidad cronológica de los registros.
🔍 Segmentos por Edad

Distribución demográfica uniforme (18 a 80 años): La base de clientes abarca todo el rango etario de forma homogénea, con una mediana de 48 años (50 % central entre 33 y 63 años) y sin concentrarse en una generación específica.
Adopción independiente de la edad: Tanto el Plan Básico como el Plan Premium muestran curvas de densidad y proporciones paralelas en todos los tramos de edad. El Plan Básico lidera con aproximadamente el doble de volumen en cada grupo, evidenciando que la edad no condiciona la elección de un plan.
📊 Segmentos por Nivel de Uso

Consumo estándar (el núcleo de la base): La gran mayoría de los clientes presenta un uso moderado y predecible:
Mensajes: Distribución normal centrada en 5 mensajes (la mayoría envía entre 3 y 8; mediana en 5).
Llamadas: Concentración centrada en 4 llamadas (la mayoría realiza entre 2 y 7; mediana en 4).
Minutos: Asimetría positiva con un 50 % central consumiendo entre 11 y 32 minutos (mediana en 19.78 min) y un pico general entre 15 y 20 minutos.
Paridad de comportamiento entre planes: El Plan Básico duplica en cantidad de usuarios al Plan Premium en todos los niveles, pero ambos planes comparten exactamente el mismo patrón de consumo en mensajes, llamadas y minutos, lo que indica que pagar el plan superior no se traduce en un mayor uso tradicional de voz o SMS.
➡️ Esto sugiere que ni la edad ni el volumen de mensajes, llamadas o minutos diferencian o explican por qué un usuario elige un plan Básico o un Plan Premium. El comportamiento de consumo es idéntico en ambos segmentos, por lo que el factor decisivo de valor o diferenciación actual recae en variables externas no reflejadas en este análisis tradicional (como el consumo de datos móviles o beneficios exclusivos).

cant_mensajes (46 registros / 1.15%): Valores superiores a partir de 12 hasta 17 mensajes. Se decidió mantenerlos al ser comportamientos de consumo completamente reales de usuarios más activos, sin distorsionar la media (5.52) frente a la mediana (5.00).

cant_llamadas (30 registros / 0.75%): Valores superiores entre 11 y 15 llamadas. Se decidió mantenerlos por ser plausibles dentro de un uso normal con un impacto mínimo en la media (4.48 vs. mediana 4.00).

cant_minutos_llamada (109 registros / 2.73%): Concentración superior a partir de los 61.86 minutos, alcanzando un máximo de 155.69 minutos (2.6 horas). Se decidió mantenerlos porque, aunque elevan ligeramente la media (23.32 min) frente a la mediana (19.78 min), reflejan a usuarios reales de alto consumo (heavy users) cuyo descarte implicaría perder información valiosa sobre el segmento con mayor potencial de monetización o necesidad de planes superiores.

💡 Recomendaciones Rediseñar la propuesta de valor del Plan Premium: Dado que los usuarios Premium no consumen más minutos ni mensajes que los Básicos, se debe desplazar el atractivo comercial hacia los datos móviles (GB), velocidad o servicios digitales exclusivos, eliminando la premisa de voz/SMS ilimitados que el usuario promedio no explota.

Impulsar campañas dirigidas por consumo y no por edad: Descartar la segmentación demográfica por edad para la migración de planes y enfocar las ofertas del Plan Premium directamente hacia los 109 usuarios de alta demanda de minutos (que superan los 62 minutos) y usuarios activos de mensajes.

Crear planes flexibles o complementos: Ofrecer paquetes adicionales de minutos para los usuarios del Plan Básico con picos de llamadas largas (hasta 155 minutos), permitiendo monetizar su uso intensivo sin forzar una fricción de salto al Plan Premium.
