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
   impacto o de solo procedimiento** (comprobar que no hay B.20-27). Hay que esperar a SAP igualmente, porque el
   informe RPC190E0 tendrá que reconocer el registro tipo 3.

## Pendiente de comprobar en sistema (DH2 y T02)

- Empleados o perceptores con región fiscal Álava (01) en Correos y REH.
- Subclaves B 20-27 de Álava en V_T5E41 y uso en IT0090 / acumulación del 190.
- Si se pagan por nómina prestaciones de previsión social (clave B).
- Claves L.05/L.10/L.27/L.99 de Álava con gastos (SS) detraídos.
- Componentes propios del 190 (SE18/SE19, objetos Z sobre RPC190E0).
