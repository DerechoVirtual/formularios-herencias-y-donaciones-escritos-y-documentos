---
name: indice
description: "Índice de los 71 formularios de Herencias, testamentos y donaciones — Contestaciones y oposiciones, Recursos, Escritos de trámite y Comunicaciones y cartas. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Herencias, testamentos y donaciones — Contestaciones y oposiciones, Recursos, Escritos de trámite y Comunicaciones y cartas: índice de formularios

> Plugin `formularios-herencias-y-donaciones-escritos-y-documentos` · 71 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las sucesiones: testamentos (también forales), aceptación y renuncia de la herencia, declaración de herederos, partición y división judicial, legítimas, colación, desheredación, albaceas y contadores-partidores, y donaciones.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-herencias-y-donaciones-escritos-y-documentos:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-herencias-y-donaciones`: Demandas y solicitudes I
- `formularios-herencias-y-donaciones-demandas-2`: Demandas y solicitudes II
- `formularios-herencias-y-donaciones-actas-y-contratos`: Actas, estatutos y escrituras y Contratos y pactos

### Contestaciones, oposiciones y alegaciones (11)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0490 | Escrito de oposición a las operaciones particionales del contador | `escrito-oposicion-operaciones-particionales-contador-civ-0490` |
| CIV-2339 | Oposición del acreedor de la herencia al reparto mientras no se pague o garantice su crédito | `oposicion-acreedor-herencia-reparto-mientras-no-pague-civ-2339` |
| CIV-2341 | Contestación a la demanda de nulidad de la institución de heredero por desheredación injusta | `contestacion-demanda-nulidad-institucion-heredero-civ-2341` |
| CIV-2360 | Oposición del acreedor del causante con título ejecutivo a que se haga la partición de la herencia | `oposicion-acreedor-causante-titulo-ejecutivo-haga-civ-2360` |
| CIV-2361 | Oposición del heredero a la división judicial por existir un testamento ológrafo posterior | `oposicion-heredero-division-judicial-existir-civ-2361` |
| CIV-2362 | Oposición del heredero a las operaciones divisorias del contador por error de cálculo | `oposicion-heredero-operaciones-divisorias-contador-civ-2362` |
| CIV-2364 | Oposición del heredero a las operaciones divisorias por no capitalizar el usufructo legal | `oposicion-heredero-operaciones-divisorias-no-civ-2364` |
| CIV-2377 | Oposición de los coherederos a la división pedida por un legatario por haber contador designado | `oposicion-coherederos-division-pedida-legatario-haber-civ-2377` |
| CIV-2378 | Oposición del heredero a la división judicial porque el causante nombró un contador-partidor | `oposicion-heredero-division-judicial-porque-causante-civ-2378` |
| CIV-2389 | Contestación que se opone a la nulidad de una compraventa simulada y al complemento de la legítima | `contestacion-opone-nulidad-compraventa-simulada-civ-2389` |
| CIV-2391 | Contestación por falta de representación del administrador de la herencia tras declarar herederos | `contestacion-falta-representacion-administrador-civ-2391` |
### Recursos (1)

| Código | Formulario | Skill |
|---|---|---|
| CIV-2371 | Recurso de reposición contra la admisión de la partición pedida por un legatario de parte alícuota | `recurso-reposicion-contra-admision-particion-pedida-civ-2371` |
### Comunicaciones, requerimientos y cartas (8)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0423 | Solicitud al notario de testamento abierto de una persona judicialmente incapacitada | `solicitud-notario-testamento-abierto-persona-civ-0423` |
| CIV-0437 | Solicitud notarial de requerimiento para aceptar o repudiar la herencia (Derecho civil catalán) | `solicitud-notarial-requerimiento-aceptar-repudiar-civ-0437` |
| CIV-0468 | Solicitud notarial de adveración, apertura y protocolización de testamento cerrado | `solicitud-notarial-adveracion-apertura-protocolizacion-civ-0468` |
| CIV-0469 | Solicitud notarial de adveración y protocolización de testamento ológrafo | `solicitud-notarial-adveracion-protocolizacion-civ-0469` |
| CIV-0470 | Requerimiento inicial ante notario para la declaración de herederos abintestato | `requerimiento-inicial-ante-notario-declaracion-civ-0470` |
| CIV-0471 | Requerimiento notarial para que el heredero acepte o repudie la herencia (interrogatio in iure) | `requerimiento-notarial-heredero-acepte-repudie-civ-0471` |
| CIV-0475 | Solicitud de hacer definitiva la posesión interina de bienes hereditarios sin reclamación en 40 días | `solicitud-hacer-definitiva-posesion-interina-bienes-civ-0475` |
| CIV-2359 | Solicitud del legatario de parte alícuota para que se divida judicialmente la herencia | `solicitud-legatario-parte-alicuota-divida-civ-2359` |
### Escritos de trámite y otros (51)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0410 | Escrito a la notaría del heredero que delibera sin tener los bienes de la herencia | `escrito-notaria-heredero-delibera-sin-tener-bienes-civ-0410` |
| CIV-0411 | Escrito a la notaría aceptando a beneficio de inventario con los bienes en poder del heredero | `escrito-notaria-aceptando-beneficio-inventario-bienes-civ-0411` |
| CIV-0412 | Escrito a la notaría del heredero que delibera teniendo los bienes de la herencia | `escrito-notaria-heredero-delibera-teniendo-bienes-civ-0412` |
| CIV-0413 | Escrito al tribunal aceptando la herencia a beneficio de inventario sin tener los bienes el heredero | `escrito-tribunal-aceptando-herencia-beneficio-civ-0413` |
| CIV-0415 | Manifestación de herencia testada por el hijo del causante como heredero único | `manifestacion-herencia-testada-hijo-causante-como-civ-0415` |
| CIV-0416 | Manifestación de herencia intestada por el cónyuge como heredero único | `manifestacion-herencia-intestada-conyuge-como-heredero-civ-0416` |
| CIV-0431 | Renuncia al usufructo de fidelidad según el Derecho navarro | `renuncia-usufructo-fidelidad-segun-derecho-navarro-civ-0431` |
| CIV-0444 | Codicilo según el Derecho civil de Baleares (Mallorca y Menorca) | `codicilo-segun-derecho-civil-baleares-mallorca-menorca-civ-0444` |
| CIV-0451 | Sucesión paccionada con institución de heredero para después de los días según el Derecho aragonés | `sucesion-paccionada-institucion-heredero-despues-dias-civ-0451` |
| CIV-0458 | Cuaderno particional de herencia testada con viuda e hijos y liquidación de gananciales | `cuaderno-particional-herencia-testada-viuda-e-hijos-civ-0458` |
| CIV-0460 | Compromiso de venta de bienes de la herencia | `compromiso-venta-bienes-herencia-civ-0460` |
| CIV-0464 | Cuaderno particional de herencia testada con viuda e hijos, gananciales y conmutación de usufructo | `cuaderno-particional-herencia-testada-viuda-e-hijos-civ-0464` |
| CIV-0474 | Otrosí de demanda de división de herencia sobre intervención del Fiscal hasta nombrar defensor | `otrosi-demanda-division-herencia-sobre-intervencion-civ-0474` |
| CIV-0484 | Escrito de los contadores que devuelve los autos y presenta el cuaderno particional | `escrito-contadores-devuelve-autos-presenta-cuaderno-civ-0484` |
| CIV-0485 | Cuaderno particional presentado por el contador | `cuaderno-particional-presentado-contador-civ-0485` |
| CIV-0486 | Cuenta final complementaria del administrador de la herencia | `cuenta-final-complementaria-administrador-herencia-civ-0486` |
| CIV-0489 | Cuenta final justificada del administrador de la herencia | `cuenta-final-justificada-administrador-herencia-civ-0489` |
| CIV-0492 | Escrito pidiendo alzar la suspensión del juicio divisorio por prejudicialidad penal | `escrito-pidiendo-alzar-suspension-juicio-divisorio-civ-0492` |
| CIV-2336 | Petición de autorizar reparaciones extraordinarias y vender bienes de la herencia intervenida | `peticion-autorizar-reparaciones-extraordinarias-vender-civ-2336` |
| CIV-2340 | Escrito del Fiscal como defensor de un pariente que pide sobreseer la intervención de la herencia | `escrito-fiscal-como-defensor-pariente-pide-sobreseer-civ-2340` |
| CIV-2346 | Cuaderno de operaciones particionales de la herencia otorgado por los herederos | `cuaderno-operaciones-particionales-herencia-otorgado-civ-2346` |
| CIV-2348 | Documento privado de donación remuneratoria | `documento-privado-donacion-remuneratoria-civ-2348` |
| CIV-2352 | Otrosí que pide intervenir el caudal en la declaración de herederos dentro de la división judicial | `otrosi-pide-intervenir-caudal-declaracion-herederos-civ-2352` |
| CIV-2353 | Escrito del contador-partidor que pide al tribunal el nombramiento de un perito | `escrito-contador-partidor-pide-tribunal-nombramiento-civ-2353` |
| CIV-2354 | Escrito del administrador de la herencia que acredita la fianza constituida en metálico | `escrito-administrador-herencia-acredita-fianza-civ-2354` |
| CIV-2355 | Petición de todos los interesados de cesar la intervención de la herencia al pagar a los acreedores | `peticion-todos-interesados-cesar-intervencion-herencia-civ-2355` |
| CIV-2356 | Escrito del contador-partidor que reclama el pago de sus honorarios en la división judicial | `escrito-contador-partidor-reclama-pago-honorarios-civ-2356` |
| CIV-2357 | Escrito del contador-partidor que pide a los herederos la entrega de la documentación de la herencia | `escrito-contador-partidor-pide-herederos-entrega-civ-2357` |
| CIV-2363 | Escrito del heredero que se muestra conforme con las operaciones divisorias de la herencia | `escrito-heredero-muestra-conforme-operaciones-civ-2363` |
| CIV-2365 | Petición de entregar a los herederos los bienes adjudicados al constar pagadas las deudas | `peticion-entregar-herederos-bienes-adjudicados-constar-civ-2365` |
| CIV-2366 | Escrito que aporta el avalúo de la herencia y pide reanudar la oposición al cuaderno particional | `escrito-aporta-avaluo-herencia-pide-reanudar-oposicion-civ-2366` |
| CIV-2367 | Declinatoria de los coherederos en la división judicial por haber previsto el testador un arbitraje | `declinatoria-coherederos-division-judicial-haber-civ-2367` |
| CIV-2369 | Petición del coheredero para suspender la división de herencia por prejudicialidad penal | `peticion-coheredero-suspender-division-herencia-civ-2369` |
| CIV-2370 | Otrosí de la solicitud de división de herencia que pide formar inventario de los bienes | `otrosi-solicitud-division-herencia-pide-formar-civ-2370` |
| CIV-2372 | Otrosí de la solicitud de división de herencia que pide intervenir el caudal hereditario | `otrosi-solicitud-division-herencia-pide-intervenir-civ-2372` |
| CIV-2373 | Otrosí de la solicitud de división de herencia sobre la intervención del Ministerio Fiscal | `otrosi-solicitud-division-herencia-sobre-intervencion-civ-2373` |
| CIV-2374 | Petición del acreedor del difunto para que se intervenga judicialmente la herencia | `peticion-acreedor-difunto-intervenga-judicialmente-civ-2374` |
| CIV-2375 | Petición de sustituir al administrador de la herencia por falta de capacidad para el cargo | `peticion-sustituir-administrador-herencia-falta-civ-2375` |
| CIV-2376 | Personación de los representantes del concebido no nacido en la partición, pidiendo inventario | `personacion-representantes-concebido-no-nacido-civ-2376` |
| CIV-2379 | Escrito de algunos herederos que dispensan al administrador de la herencia de prestar caución | `escrito-algunos-herederos-dispensan-administrador-civ-2379` |
| CIV-2380 | Escrito del coheredero que afianza el crédito del acreedor del causante para evitar su oposición | `escrito-coheredero-afianza-credito-acreedor-causante-civ-2380` |
| CIV-2381 | Personación en la partición judicial de la herencia del representante legal de un coheredero | `personacion-particion-judicial-herencia-representante-civ-2381` |
| CIV-2382 | Escrito de todos los herederos que dispensan de común acuerdo al administrador de prestar caución | `escrito-todos-herederos-dispensan-comun-acuerdo-civ-2382` |
| CIV-2383 | Escrito del administrador de la herencia que acredita la fianza constituida mediante aval bancario | `escrito-administrador-herencia-acredita-fianza-civ-2383` |
| CIV-2384 | Escrito de todos los interesados con un avalúo pactado de la herencia para alzar la suspensión | `escrito-todos-interesados-avaluo-pactado-herencia-civ-2384` |
| CIV-2385 | Escrito de todos los interesados que pide poner fin a la intervención judicial de la herencia | `escrito-todos-interesados-pide-poner-fin-intervencion-civ-2385` |
| CIV-2386 | Petición del cónyuge viudo, administrador de la herencia, para que se le exima de prestar caución | `peticion-conyuge-viudo-administrador-herencia-le-exima-civ-2386` |
| CIV-2387 | Petición del coheredero de un plazo para que el contador presente las operaciones divisorias | `peticion-coheredero-plazo-contador-presente-civ-2387` |
| CIV-2388 | Escrito del acreedor de un coheredero que pide intervenir en la partición judicial de la herencia | `escrito-acreedor-coheredero-pide-intervenir-particion-civ-2388` |
| CIV-2393 | Cuaderno particional de la herencia intestada de un causante sin hijos a favor de sus hermanos | `cuaderno-particional-herencia-intestada-causante-sin-civ-2393` |
| CIV-2400 | Documento privado de venta por los herederos testamentarios antes de adjudicarse la herencia | `documento-privado-venta-herederos-testamentarios-antes-civ-2400` |
