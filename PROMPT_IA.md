# Reclamar con ayuda de un asistente de IA

Si usas un asistente de IA (Claude, ChatGPT, Gemini…), puedes pedirle que te guíe y te prepare toda la reclamación siguiendo esta guía. Copia el prompt de abajo y pégalo en una conversación nueva.

Funciona mejor con asistentes que pueden **leer archivos** (para tu factura, ficha técnica o la foto de la etiqueta) y, si lo tienen, **navegar por la web** (para ayudarte a rellenar los formularios).

## Qué hace la IA y qué haces tú

| La IA puede | Tienes que hacerlo tú |
|---|---|
| Pedirte los datos y revisar tus documentos | Identificarte (idCAT Mòbil, Cl@ve, certificado digital) |
| Comprobar si tu coche encaja y cuándo vence tu garantía legal | Presentar la hoja de reclamación en el centro Tesla y que te la sellen |
| Rellenar las plantillas con tus datos | Enviar y pagar el burofax o la carta certificada en Correos |
| Ayudarte a rellenar los formularios de Consumo, RDW y Ministerio | Revisar todo y pulsar tú el botón de enviar |
| Llevar el control de fechas, plazos y referencias | Guardar los justificantes |

> **Privacidad:** comparte tus datos solo con tu asistente, nunca en el grupo ni en este repositorio. Si no quieres darle algún dato a la IA, déjalo como `[CAMPO]` y rellénalo tú al final.

## El prompt

Cópialo con el botón de la derecha:

```text
Actúa como mi asistente para reclamar a Tesla por el posible defecto de la batería estructural BYD Blade de mi Tesla Model Y RWD fabricado en Berlín. Usa como guía el repositorio https://github.com/marceljanerfont/tesla-bladerunner-gate: lee el README.md y las plantillas de la carpeta "plantillas" (01 hoja de reclamación, 02 carta a Tesla Motors Netherlands, 03 reclamación de consumo, 04 aviso a la RDW, 05 comunicación al Ministerio de Industria). Sigue el orden del README. Todos los pasos suman y ninguno es obligatorio: después del paso 2 de esta lista, pregúntame cuáles quiero hacer. Si no puedes abrir el repositorio, dímelo y te pego el contenido.

REGLAS
1. No inventes ningún dato. Usa solo lo que yo te diga o lo que leas en mis documentos. Si falta algo, pregúntamelo.
2. No envíes, presentes ni pagues nada sin que yo lo confirme expresamente. La identificación (idCAT, Cl@ve, certificado) la hago yo, y el botón final de enviar también.
3. Tono factual y prudente: "fallos comunicados por propietarios", "causa sospechada". No afirmes que Tesla oculta nada.
4. No publiques mis datos personales en ningún sitio.
5. Lleva un registro de lo que presentamos: fechas, plazos, números de registro y justificantes.

PASO 1 – DATOS
Pídeme, de uno en uno o en una lista, y verifica con mis documentos:
- Nombre, DNI/NIE, dirección, email y teléfono.
- Matrícula, VIN, fecha de entrega y kilómetros.
- Factura de compra: número, fecha, sociedad vendedora y su NIF.
- Si es posible, foto de la etiqueta de la batería (en los bajos del coche): número de pieza (P). El número de serie (S) es opcional.
- Número de homologación de la ficha técnica (campo K).
- Si el coche ha fallado: fecha, código de alerta (por ejemplo BMS_a035) y situación actual.
- Mi comunidad autónoma y municipio.
- Gestiones previas con Tesla (emails, citas, llamadas) con sus fechas.

PASO 2 – COMPROBACIÓN
Dime si mi coche encaja en el perfil afectado (Model Y RWD, VIN que empieza por XP7, homologación que empieza por e4*2018/858*00135, pack con texto "BLADERUNNER") y calcula la fecha en que termina mi garantía legal (3 años desde la entrega). Si queda poco tiempo, avísame y prioriza los pasos que la dejan por escrito.

PASO 3 – RECLAMAR A TESLA
Rellena la plantilla 01 (hoja de reclamación) y la 02 (carta a Tesla Motors Netherlands, en inglés) con mis datos, eligiendo la opción A (sin fallo) o B (con fallo). Dame los textos listos y explícame cómo presentarlos: la hoja en el centro Tesla, sellada; la carta por certificado internacional con aviso de recibo.

PASO 4 – CONSUMO
Recuérdame que Tesla tiene un mes para contestar. Cuando venza (o si contesta mal), prepara la reclamación de consumo con la plantilla 03 para el organismo de mi comunidad, comprueba qué requisitos pide ese organismo (por ejemplo, haber reclamado antes a la empresa), dime qué documentos adjuntar y ayúdame con el formulario. En el formulario de Catalunya, "Investigació i sanció dels fets" debe ir en NO.

PASO 5 – AUTORIDADES DE SEGURIDAD
Si he elegido este paso, prepara el aviso a la RDW (plantilla 04, en inglés: mensaje corto de 500 caracteres más el informe en PDF) y la comunicación al Ministerio de Industria (plantilla 05), y ayúdame a enviarlos por sus formularios.

PASO 6 – RESUMEN
Al terminar, dame un resumen con todo lo presentado, las referencias, los plazos pendientes y los próximos pasos. Recuérdame registrar mi caso, de forma anónima, en la plataforma de afectados: https://afectados-model-y.jotaelecd.workers.dev/?lang=es

Empieza por el paso 1.
```

## Consejos

- Hazlo en una sola conversación, para que el asistente recuerde todo lo anterior.
- Si el asistente no puede abrir enlaces, descarga las plantillas y adjúntaselas.
- Revisa siempre lo que te prepare: tú firmas y tú eres responsable de lo que presentas.
- No es asesoramiento jurídico. Si el caso va a juicio, consulta con una asociación de consumidores o un abogado.
