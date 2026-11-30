# telecom-analysis
📊 Análisis de Comportamiento y Segmentación de Clientes — ConnectaTel

Este proyecto realiza un Análisis Exploratorio de Datos (EDA) y una segmentación de usuarios para la empresa de telecomunicaciones ConnectaTel. El objetivo principal es evaluar los patrones de consumo (llamadas, minutos y mensajes) y las características demográficas de los clientes para identificar oportunidades de mejora en los planes actuales (Básico vs. Premium) y detectar segmentos de alto valor.

🎯 Objetivo del Proyecto

Diagnosticar la calidad e integridad de los datos históricos de usuarios, planes y registros de uso.

Analizar la distribución demográfica (edad) y de consumo (mensajes, llamadas y minutos) segmentada por tipo de plan.

Detectar valores atípicos (outliers) de uso extremo y evaluar su impacto en el negocio.

Generar recomendaciones estratégicas basadas en datos para optimizar la oferta comercial e impulsar estrategias de upselling hacia el Plan Premium.

🗂️ Datasets Utilizados

El análisis integra tres fuentes de datos principales:

users (4,000 registros): Información demográfica y de cuenta de los clientes (user_id, first_name, last_name, age, city, reg_date, plan, churn_date).

plans (2 registros): Características y tarifas de los planes ofrecidos por la compañía (plan_name, messages_included, gb_per_month, minutes_included, usd_monthly_pay, usd_per_gb, usd_per_message, usd_per_minute).

usage (40,000 registros): Historial transaccional de interacciones de los usuarios (id, user_id, type [call/text], date, duration, length).

🔍 Etapas del Análisis Realizadas

Exploración y Diagnóstico de Calidad de Datos:

Identificación y tratamiento de valores nulos estructurales (MAR) en duration (22,076 registros de texto) y length (17,896 registros de llamadas).

Gestión de datos faltantes en city (recuperación/limpieza de ubicaciones), churn_date (conservación de nulos al representar usuarios activos) y date (imputación mínima para mantener continuidad cronológica).

Ingeniería de Características y Agregación:

Consolidación de métricas de consumo por usuario (cant_mensajes, cant_llamadas, cant_minutos_llamada), resultando en una base analítica limpia de 3,999 usuarios activos.

Creación de segmentos de edad (Joven, Adulto, Adulto Mayor) y niveles de uso (Bajo uso, Uso medio, Alto uso).

Análisis Univariado y Bivariado:

Visualización mediante histogramas con curvas de densidad (KDE) para comparar el comportamiento entre los usuarios del Plan Básico y Plan Premium.

Detección y Evaluación de Outliers (Método IQR):

Cálculo de límites superiores y evaluación estadística en mensajes (1.15 % outliers), llamadas (0.75 % outliers) y minutos (2.73 % outliers), justificando su conservación como heavy users reales.

Síntesis Ejecutiva y Recomendaciones:

Formulación de conclusiones de negocio y propuestas de reestructuración de planes.

🚀 Cómo Ejecutar el Notebook

Puedes ejecutar este análisis fácilmente en la nube utilizando Git hub sin necesidad de configurar un entorno local:

Ingresa a github.
1. copian y pega el link en un buscador del repositorio público del proyecto: https://github.com/julianalvarezr8-bit/telecom-analysis.
2. Entra a README donde encontraras todo lo relacionado al proyecto
3. Entra a S7 Version-Estudiante-Project-ConnectaTel.ipnynb para ver todo el proceso del analisis. 
