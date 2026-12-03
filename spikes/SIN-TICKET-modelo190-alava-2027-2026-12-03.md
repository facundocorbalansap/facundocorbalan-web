# Modelo 190 de Álava, ejercicio 2026 (se presenta desde el 1-1-2027)

Fecha del análisis: 3-12-2026. Sin ticket SESP todavía.

## Norma

- **Orden Foral 705/2026, de 13 de noviembre**, de la Diputación Foral de Álava (Hacienda, Finanzas y Presupuestos).
  BOTHA núm. 135, de 23-11-2026, ref. 2026-03300.
  https://www.araba.eus/botha/Boletines/2026/135/2026_135_03300_C.pdf (leído el 3-12-2026)
- Modifica la OF 772/2021 (modelo 190), la OF 761/2011 (modelo 193) y la OF 36/2021 (modelo 184).
- Motivo: Norma Foral 3/2025 (previsión social, "segundo pilar"). Desde el 1-1-2026 se separa, en las
  prestaciones de previsión social, la parte de aportaciones (rendimiento del trabajo) de la rentabilidad
  (rendimiento del capital mobiliario, con exención si se cobra en forma de renta).
- Entra en vigor al día siguiente de publicarse. Se aplica a las declaraciones que se presenten **desde el
  1-1-2027, con la información del año 2026**.
- Sigue a la OF 706/2025 (BOTHA núm. 2, de 5-1-2026), que en el 190 del ejercicio 2025 añadió los bloques de
  previsión social del registro tipo 1 (posiciones 301-429) y la posición 389 del tipo 2. SAP la entregó
  (RCM GSREQSE-14833, entregado 9-1-2026).

## Cambios en el 190 de Álava (artículo primero)

| # | Qué cambia | Dónde |
|---|---|---|
| 1 | Se **suprime la subclave 27** de la clave B | Tipo 2, posiciones 79-80 |
| 2 | Nueva redacción del campo "Gastos" (art. 22 a) NF 33/2013): claves A, B, C y E.01; y, como excepción, **puede** informarse en L.05, L.10, L.27 y L.99 si se detrajeron gastos deducibles pese a estar exentas | Tipo 2, posiciones 184-196 |
| 3 | Nuevo campo **"Identificador de registro"**, obligatorio solo para clave B subclaves 20 a 26. Blancos pasan a 395-480 | Tipo 2, posiciones 481-500 |
| 4 | Nuevo **registro tipo 3 "registro de prestación"**, solo para clave B subclaves 20 a 26: plan de previsión, tipo de percepción (capital/renta), fecha de contingencia, derechos consolidados, prestación, modo de cálculo del rendimiento, aportaciones empresariales antes y después del 1-1-2026, rendimiento de capital mobiliario, fecha primera percepción, incumplimiento de exención | Registro nuevo, 500 posiciones |

El artículo segundo (modelo 193: clave C, naturalezas 20 y 21 nuevas, identificador 481-500) y el tercero
(modelo 184) no los genera la nómina. Se mencionan solo para descartar.

## SAP (Notion, 3-12-2026)

- RCM: no hay entrada de Álava para el 190 del ejercicio 2026. La única del 190/2026 es la estatal
  (GSREQSE-17739, proyecto de orden AEAT, "En evaluación", sin nota y sin requisitos de HCM/Payroll).
- Histórico de cambios de Nómina España: no tiene fila para la OF 705/2026.
- Fuente del texto: BOTHA (en Notion no estaba).

## Impacto previsto en la entrega (se deduce; no se probó en sistema)

1. **Registro tipo 3 e identificador:** solo afectan a la clave B subclaves 20-26 (prestaciones de sistemas de
   previsión social). Normalmente las paga la EPSV, el plan o la aseguradora, no la nómina. Impacto en nómina
   solo si el cliente paga desde SAP prestaciones de previsión social a perceptores de Álava (p. ej. pensiones
   complementarias pagadas directamente). Se deduce: bajo para Correos y REH.
2. **Supresión de B.27:** comprobar si existe y si está asignada en V_T5E41 / V_5E41_B / IT0090 para la región
   01 (Álava). Si algún perceptor la tiene, hay que reasignarla antes de generar el fichero.
3. **Campo Gastos en claves L:** el texto dice "podrá", así que es opcional. No se comparó con la redacción
   anterior de la OF 772/2021: queda pendiente saber si es nuevo o solo se reescribió.
4. **Longitud del registro tipo 2:** las posiciones 481-500 pasan de blancos a un campo, que va vacío fuera de
   B.20-26. Sin efecto para quien no tenga esas subclaves.
5. Conclusión provisional: para un pagador de nómina "normal" con empleados en Álava el cambio se deduce **sin
   impacto o de solo procedimiento** (comprobar que no hay B.20-27). Correos no recibe notas de SAP: si hiciera
   falta el registro tipo 3, lo tendría que desarrollar Rimini.

## Pendiente de comprobar en sistema (DH2 y T02)

- Empleados o perceptores con región fiscal Álava (01) en Correos y REH.
- Subclaves B 20-27 de Álava en V_T5E41 y uso en IT0090 / acumulación del 190.
- Si se pagan por nómina prestaciones de previsión social (clave B).
- Claves L.05/L.10/L.27/L.99 de Álava con gastos (SS) detraídos.
- Componentes propios del 190 (SE18/SE19, objetos Z sobre RPC190E0).

## Comprobado en DH2 (Correos), 3-12-2026, mandante 202, solo lectura

Todo por SM30 (visualizar) y SE16. No se modificó nada.

1. **Código de Álava.** El "Modificador de IRPF" (campo CODAU, elemento CODAU) es el código oficial de provincia
   de Hacienda (ayuda F1 del campo). En el sistema de Correos: **01 = Álava**, 20 = Gipuzkoa, **99 = territorio
   común** (los registros de PA0062 de territorio común tienen 99). Se deduce 48 = Bizkaia y 31 = Navarra; no se
   miró.
2. **V_T5E41 (Claves y subclaves de percepción), modificador 01:** existen B.20 a B.26 (Previsión Social, desde
   1-1-2015) y **B.27 "Percepciones de la pandemia de la COVID-19 (Previsión Social)", válida del 1-1-2020 al
   31-12-9999**. La B.27 sigue abierta: si se quiere reflejar la supresión, habría que delimitarla al 31-12-2025.
   También está B.99 (desde 1-1-2025). La vista tiene 834 entradas en total.
3. **Empleados de Álava.** PA0062 (datos fiscales) con CODAU = 01 y fin de validez desde el 1-1-2026: **1.313
   registros** (son registros, no empleados distintos; no se contaron empleados). Con clave B: **0**. Con clave L
   como clave principal: **0** (se esperaba: las L salen de conceptos de nómina, no del infotipo).
4. **Clave B en todo el sistema.** PA0062 con clave B vigente en 2026: 5 registros, **todos de territorio común
   (CODAU 99)**, de 2013 y 2021. Ninguno de Álava.
5. **PA0090 (ajustes/percepciones de IRPF).** Con CODAU = 01 vigentes en 2026: 76 registros, todos clave A
   (referencia AJU_IRPF, ajustes 2025/2026 del 1-3-2026). Con subclave 20 a 27: **0**.
   PA0090 tiene un campo propio **ZZORIGEN** ("Origen"). Identificado, no analizado.
6. **Componentes propios del 190** (TADIR, objetos Z*190*: 92). Identificados, no analizados por dentro:
   - Ampliación sobre el estándar: **ZHRX_ENH_RPC190E0_01** (programa, paquete ZHRTV01).
   - Implementaciones de ampliación ZH_01900, ZH_01901, ZH_01902, ZH_01903, ZH_01905, ZH_01909 (ENHO, paquetes
     ZHRPY01/ZHRMS01). No se miró a qué punto se enganchan.
   - Generador propio del fichero por TemSe e interfaz "Nexea": clases ZCL_H_190_NEXEA, ZCL_H_FICHERO_NEXEA_190,
     ZCL_H_GESTOR_HILOS_190…; programas ZHRIPY_GRABAR_TEMSE_190, ZHRX_GRABAR_TESME_190, ZHRX_NEXEA_190,
     ZHR_ANEXO_190; transacciones ZH_MAPEO190, ZH_CL_GASTO_190, ZH_190_DIETAS.
   - Tablas de diseño de registro por año ZTP_T190_<año>_R1 / _R2 / _2F, de 2016 a **2025** (no hay 2026).
     Según su descripción, R1 = tipo de registro 1, R2 = tipo de registro 2 y **2F = tipo de registro 2 foral
     Navarra**. No hay tablas para Álava.
   - Tabla ZTP_CL_GASTO_190 ("Clases de gasto a contemplar en el 190"): relacionada con el campo Gastos, pero no se
     abrió.
   - Dueño y uso real (qué genera el fichero que se presenta a Álava): **no se comprobó**.

### Qué cambia en la conclusión

- Para Correos se confirma lo deducido en datos: **ningún perceptor de Álava con clave B** (ni 20-26 ni 27), así que
  el registro tipo 3, el identificador 481-500 y la supresión de B.27 no tienen casos en 2026.
- B.27 sigue abierta en V_T5E41 para Álava. Delimitarla es opcional (no hay nadie que la use); se deja como
  decisión de Facu.
- **Matiz nuevo:** Correos no depende solo de RPC190E0. Tiene una ampliación propia sobre RPC190E0 y un generador
  propio del fichero (TemSe/Nexea) con diseños de registro por año. Si ese generador es el que produce el fichero
  de Álava, el cambio del tipo 2 (posiciones 481-500) y el registro tipo 3 le afectan al componente propio, no
  solo al estándar. Como no hay casos B en Álava, el efecto práctico se deduce nulo, pero la longitud del registro
  y el relleno 395-480 sí hay que revisarlos en el diseño propio si genera el foral de Álava. Se identifica y no se
  estima, según la regla de componentes propios.

### No se pudo comprobar (pendiente)

- **Claves L.05/L.10/L.27/L.99 de Álava con gastos:** están en conceptos de nómina y acumulación del 190, no en
  PA0062. No se miró la asignación de conceptos a claves ni los resultados de nómina.
- Qué genera realmente el fichero de Álava (estándar o el generador Nexea/TemSe) y a qué puntos se enganchan
  ZHRX_ENH_RPC190E0_01 y las ENHO ZH_019xx. No se revisó SE18/SE19 por punto de ampliación.
- T02 (REH): no se entró.
- No se miró si DH2 es igual a producción (gestión de versiones).

### Lo que queda en DH2

- Nada. La ventana de SAP propia se cerró en la segunda sesión. Sin variantes, jobs, spools ni ficheros creados.

## Segunda sesión en DH2, 3-12-2026 (mandante 202, solo lectura)

Sistema confirmado en Sistema > Status: DH2, mandante 202.

1. **Claves L de Álava (T5EI5, asignación de conceptos de nómina a clave y subclave, región 01, vigentes en
   2026):**

   | Subclave | Conceptos | Desde |
   |---|---|---|
   | L.01 | 9PE2 | 1-3-2017 |
   | L.05 | /4L0, 2057, 4010 | 2014, 2017, 1900 |
   | L.24 | 2501, 2505, 2521, 2541, 2561, 2565 | 2025 (2521 desde 2026) |
   | L.25 | 2567 | 2025 |
   | L.28 | 4002 | 2019 |

   De las subclaves que cita la OF 705/2026 para el campo Gastos (L.05, L.10, L.27, L.99), **solo L.05 tiene
   conceptos asignados en Álava**. L.10, L.27 y L.99 no tienen ninguno. Las mismas subclaves aparecen para las
   regiones 20 y 31.
   No se miró si los conceptos de L.05 detraen cuotas de Seguridad Social, ni si hubo importes en 2026 (resultados
   de nómina). Como el texto dice "podrá", informar Gastos en L.05 es opcional.
2. **ZTP_CL_GASTO_190 no tiene que ver con el campo Gastos:** asigna clases de gasto de viaje (alojamiento, taxi,
   hotel, kilometraje…) a la subclave L.01 (dietas). Va con ZHRRTV_EXTRACCION_DIETAS_190 ("Extracción de datos de
   Dietas para el 190").
3. **Cómo engancha lo propio con el estándar:**
   - El include **ZHRX_ENH_RPC190E0_01 está incluido dentro de RPC190E0** (D010INC). Hay dos implementaciones de
     ampliación propias sobre RPC190E0: **ZHN5** y **ZSMARTFORM** (ENHOBJ). Se deduce que el include va por ZHN5;
     no se abrió el código.
   - Programas propios (títulos en TRDIRT): ZHRIPY_GRABAR_TEMSE_190 "Grabación TemSe 190", ZHRIPY_NEXEA_190
     "Certificado de retenciones", ZHR_ANEXO_190 "Anexo del certificado de retenciones", ZTEST_CARGA_MASIVA_190
     "Carga masiva para el certificado 190", ZHRRTV_EXTRACCION_DIETAS_190.
   - Las ENHO **ZH_019xx no son del 190**: se enganchan a MP088700, CL_OADP_MODEL, componentes Web Dynpro,
     CL_HRBAS_INFOTYPE_SERVICES y otros. Se descartan.
4. **Qué genera el fichero que se presenta a Álava:** sigue sin confirmar. El fichero sale del TemSe de RPC190E0,
   con la ampliación propia dentro. ZHRIPY_GRABAR_TEMSE_190 graba en el TemSe con diseños propios por año que solo
   cubren territorio común y Navarra. Se deduce que Álava sale por la lógica estándar de RPC190E0, con la ampliación
   ZHN5 por encima, pero no se ejecutó nada ni se leyó el código.

### Conclusión para Correos (DH2), actualizada

- **Sin casos afectados en 2026:** nadie de Álava con clave B (registro tipo 3, identificador y B.27) y, de las
  subclaves L citadas, solo L.05 tiene conceptos (y el campo Gastos es opcional).
- Componentes propios (ampliación ZHN5 / ZHRX_ENH_RPC190E0_01 dentro de RPC190E0 y generador TemSe propio):
  identificados, fuera del análisis. El análisis va solo sobre el estándar.

### ¿Hay que hacer algo? (decisión 3-12-2026, solo estándar)

Correos no recibe notas de SAP: lo que haga falta lo desarrolla Rimini. Cambio por cambio, sobre el estándar:

| Cambio de la OF 705/2026 | Casos en Correos 2026 | Qué hacer |
|---|---|---|
| Supresión de B.27 | Ninguno | Customizing: delimitar 01/B/27 en V_T5E41 al 31-12-2025, para que no se pueda asignar. Sin desarrollo |
| Gastos en L.05/L.10/L.27/L.99 | Solo L.05 tiene conceptos | Nada: es opcional ("podrá") |
| Identificador 481-500 del tipo 2 | Solo obligatorio en B.20-26: ninguno | Nada, si el estándar deja 481-500 en blanco (se deduce; comprobar) |
| Registro tipo 3 | Solo B.20-26: ninguno | Nada. Desarrollarlo solo si aparece un caso |

Conclusión: **solo procedimiento, sin desarrollo**. Delimitar B.27 (customizing) y, antes de generar el 190 de
Álava en enero de 2027, comprobar que no hay perceptores de Álava con B.20-26 (PA0062 / PA0090, CODAU 01). Si
apareciera alguno, se levanta aparte el desarrollo del registro tipo 3 y del identificador.

Para cerrarlo con evidencia: una ejecución de prueba de RPC190E0 para Álava, ejercicio 2026, en DH2, comprobando
que el registro tipo 2 tiene 500 posiciones y 481-500 en blanco. Hecha el 3-12-2026 (ver abajo).

## Ejecución de prueba de RPC190E0 en DH2, 3-12-2026

Selección: ejercicio 2026, períodos 01-12, persona jurídica CT01 (Correos y Telégrafos), modificador de impuestos
01, formato de salida 01 (la ayuda F4 del informe lo llama "Araba/Álava"), Modelo 190 con "Fichero en moneda
presentación" y TemSe. Declaración ordinaria.

1. **En diálogo no termina:** el informe lee toda la plantilla y filtra Álava en los resultados. Se cortó a los
   600 s con un dump TIME_OUT (programa SAPLHRAC, 03-12-2026 13:07:08).
2. **En fondo:** job RPC190E0 lanzado a las 13:16:06, terminado en 632 s. Spool 17808 y TemSe
   **HR_C190EC_0000009601** (43.488 bytes, UTF-16LE, caduca el 02-01-2027).
3. **Contenido (visto con RPUTMSE0, "Visualización y download de ficheros TemSe"):** 43 registros, 1 de tipo 1 y
   **42 de tipo 2**. Ordenados por clave: 3 registros L.01 y el resto A.00. **Ningún registro de clave B.**
   El spool lista además empleados rechazados por no tener infotipo 0001 a 31-12-2026 (bajas); se deduce que por
   eso salen 42 perceptores y no los más de mil registros de PA0062.
4. **Estructura del registro tipo 2 del estándar:** el desglose por campos de RPUTMSE0 termina en "Rend.gest.",
   después de los importes de reducciones por territorio (R.I. Estado, Navarra, Araba, Gipuzkoa y Bizkaia). En el
   layout del ALV no hay columnas ocultas. **El estándar no tiene ningún campo "Identificador de registro"**: las
   posiciones 481-500 no las rellena nadie.
5. **No se pudo ver la línea completa:** SP11 corta la vista antes de la posición 300 y RPUTMSE0 muestra campos, no
   posiciones. La longitud exacta de 500 y el blanco en 481-500 se deducen de la estructura, no se leyeron byte a
   byte. Para verlo habría que descargar el TemSe (botón Download de RPUTMSE0), y eso deja un fichero con datos
   personales en el equipo de Citrix. No se hizo.

### Resultado

Con los datos de 2026, el fichero estándar de Álava sale **sin registros B**, así que no lleva registro tipo 3 ni
identificador, y el tipo 2 no tiene campo en 481-500. Se confirma la conclusión: **sin desarrollo**, solo
procedimiento (delimitar la B.27 y revisar los casos B.20-26 antes de generar).

### Lo que queda en DH2 tras la prueba

- Dump TIME_OUT de las 13:07:08 (ST22).
- Job RPC190E0 de las 13:16:06 (SM37) y spool 17808.
- El TemSe HR_C190EC_0000009601 ya no está: se borró en SP11 el 03-12-2026 y SAP confirmó el borrado.
- Ventanas propias cerradas.

## Cierre de lo pendiente en DH2 (03-12-2026)

1. **Conceptos de L.05 (T512T, idioma S, MOLGA 04):** /4L0 "Renta exenta por despido", 2057 "Indemnización" y
   4010 "Sentencia sin Ret. V". Los tres son indemnizaciones por despido. Esas indemnizaciones no cotizan a la
   Seguridad Social, así que no llevan cuotas detraídas y el campo Gastos no aplica. Esto sale de la norma de
   cotización, no se leyó en resultados de nómina. Además, en el fichero de prueba de 2026 no salió ningún
   registro L.05 de Álava. **Sin impacto.**
2. **RPC190E0, DH2 frente a producción (PH2):** gestión de versiones, "Traer versiones remotas" con PH2. La
   versión activa de PH2 viene de la orden DH2K929005 (PR00016468, ajustes SPDD/SPAU, importada el
   07-12-2024). Al comparar las dos versiones activas, SAP dice "No existen diferencias en las sources de esta
   versión". Se comparó solo el programa principal, sin los includes.
3. **Customizing (V_T5E41, T5EI5) frente a producción: no se pudo.** SCMP con la conexión PH2 pide entrar en
   producción con usuario y contraseña. Se canceló sin entrar. Con SCU0 (Customizing Cross System Viewer, selección
   manual con V_T5E41, conexión PH2) pasa lo mismo: pide entrar en PH2 y se canceló. La ejecución de comparación
   0000000081 que se creó para esto se borró. Para compararlo, alguien con acceso a PH2 tiene que lanzar la
   comparación de SCU0 e iniciar sesión él mismo en PH2.
4. Ventana propia cerrada. Esta parte no deja nada en DH2.

### Sigue pendiente

- Comparar V_T5E41 (01/B) y T5EI5 (región 01) con producción: necesita acceso a PH2.
- T02 (REH).
