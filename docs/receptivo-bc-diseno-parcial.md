# Receptivo digital para Balneário Camboriú — primera versión

*   **Autor:** Hangel
*   **Estado:** Borrador
*   **Fecha:** 2026-12-16
*   **Nombre provisorio de la marca:** Be On Tour (la otra opción era "Juntos"), con la frase *we are experience* debajo.
*   **Contexto de origen:** [resumen-idea.md](./resumen-idea.md)

--------------------------------------------------------------------------------

## Resumen

Una página web pensada para celular, que se comparte por link de WhatsApp o Instagram. Es para turistas argentinos y uruguayos que llegan por su cuenta a Balneário Camboriú (BC). La página les explica cómo moverse en el bus municipal, que es gratis: eligen adónde quieren ir y ven qué línea los lleva, dónde se toma y cada cuánto pasa. Un dibujo de BC dividido en zonas les sirve para orientarse en la ciudad. Además les da un plan para el primer día, frases en portugués con su pronunciación, una agenda de encuentros grupales coordinados por el autor y un catálogo de excursiones y entradas. El turista arma un pedido en un carrito y la página lo manda como mensaje de WhatsApp al autor, que hace de coordinador y vendedor. La página no cobra: el pago y la entrega se arreglan por chat.

La página tiene dos trabajos: **ayudar al turista** y **vender** las excursiones y entradas por las que el autor cobra comisión. Esta primera versión existe para probar esas dos cosas con unos 5 turistas reales: **si la usan para hacer algo concreto sin que el autor tenga que explicarles, y si le mandan pedidos.** El resto del negocio (comisiones, entradas propias, salidas propias, mapa, pagos) depende de ese resultado y queda para versiones siguientes.

## El problema

El turista argentino o uruguayo que llega a BC sin paquete se encuentra con tres trabas:

1. **Idioma.** Los carteles, el frente de los buses, los menús y la gente están en portugués. El turista lee español y no sabe cómo preguntar.
2. **No sabe qué hacer ni cómo llegar.** No sabe que el bus es gratis, qué línea tomar ni dónde se toma. La página oficial de BC Bus tiene los horarios, pero está en portugués y organizada por línea, no por destino. Para alguien que no conoce la ciudad, es difícil de entender.
3. **Está solo.** Llega sin conocer a nadie y no tiene a quién preguntarle. Si quiere una excursión, tiene que buscar por su cuenta en agencias que no conoce.

Hoy la información existe, pero está repartida y en portugués: la página de BC Bus, las webs de cada atracción, las agencias del centro y grupos de Facebook. Además, nadie le da al turista una persona de referencia.

**La solución propuesta:** juntar esa información en una sola página en español, organizada **desde lo que el turista quiere hacer** ("quiero ir a tal lugar"), y ponerle una persona detrás: el autor, que coordina encuentros, asesora y vende las excursiones. La idea de la marca es "libre, pero no solo".

**Lo que puede salir mal con esta solución (riesgos conocidos):**

*   **Al turista puede no importarle tener una persona detrás.** Puede alcanzarle con Google Maps y preguntarle al recepcionista del hotel. La prueba tiene que medir esto, no darlo por supuesto.
*   **Todo depende del tiempo del autor.** Los encuentros, las respuestas por WhatsApp, la entrega de entradas y la actualización de la planilla los hace una sola persona. Si la página funciona, ese tiempo es el primer límite.
*   **El catálogo vende cosas que el autor todavía no tiene acordadas** (comisión con Sulway, tarifa de agencia con las atracciones). Si el turista pide algo y el autor no lo puede conseguir, la confianza se pierde en el primer pedido. Mitigación: un artículo sin precio confirmado se muestra como "Consultame" en lugar de "desde R$ X".
*   **Una mala semana puede tapar el resultado de ventas.** Si la prueba cae en días de lluvia o con poca gente, la condición de venta puede fallar por la temporada y no por la página. Por eso el autor anota el motivo de cada "no compré".
*   **El resultado de la prueba puede salir inflado.** Si el turista conoce la página porque el autor se la recomendó en persona, puede usarla por compromiso. Los turistas que llegan por un anuncio de Meta Ads no tienen ese problema, pero cada clic cuesta plata.
*   **Frecuencias de bus desactualizadas.** La página no copia horarios exactos: muestra un texto de frecuencia por línea (por ejemplo, "cada 30 min, de 6 a 24 h") y manda a la app oficial para ver el bus en tiempo real. Si la frecuencia cambia (en 2026 hubo una licitación para cambiar la empresa que opera los buses) y el autor no actualiza el texto, el turista puede esperar más de lo que dice la página.
*   **Elegir la parada correcta.** La página lista las paradas principales de cada línea, pero no sabe dónde está el turista. Para saber cuál le queda más cerca, tiene que tocar "Cómo llegar" en más de una y comparar las distancias en Google Maps. Además, todo el tramo hasta la parada depende de que el turista tenga Google Maps y la ubicación activada. El mapa sin conexión cubre la falta de datos, pero solo si el turista lo descargó antes.
*   **Teléfonos a la vista en el grupo.** En un grupo común de WhatsApp, todos los participantes ven el número de todos, incluidas las familias con chicos. Decisión del autor: entrar al grupo es opcional, y el aviso "en el grupo todos ven tu número" va junto al botón "Unirme al grupo", para que cada uno decida sabiéndolo.

## Objetivos

1.  **La prueba pasa** si, de unos 5 turistas reales, se cumplen **las dos condiciones a la vez**:
    *   **Ayuda:** al menos 3 hacen algo concreto guiándose por la página, sin preguntarle al autor (tomar el bus correcto, seguir el plan del primer día o ir a un encuentro), **y** vuelven a abrir la página otro día o se la pasan a alguien.
    *   **Venta:** al menos 2 le mandan un pedido al autor desde el carrito.

    Se cuenta el pedido enviado, no la venta cerrada: la página mide si genera interés, y cerrar la venta depende del autor por chat. Las ventas cerradas, la comisión y el motivo de cada "no compré" se anotan aparte, como información.
2.  **El turista puede tomar el bus correcto a los 7 destinos principales**, solo con la página. Los destinos son: Cristo Luz, teleférico (Unipraias), acuario, Laranjeiras, Praia Brava, Barra Norte y Barra Sul. Elige el destino, y la página le muestra qué línea tomar, por dónde pasa, en qué paradas principales se toma (incluida la Rodoviária, si corresponde) y cada cuánto pasa. (El resumen de origen hablaba de 5 destinos. El autor amplió a 7 durante la redacción, para cubrir las playas y las dos puntas de la ciudad.) Cada parada tiene un botón "Cómo llegar" que abre Google Maps con la ruta a pie desde donde está el turista hasta esa parada. Google Maps usa el GPS del celular y le muestra el camino y la distancia; la página no calcula nada de eso. La sección de buses le recomienda al turista **descargar el mapa de BC sin conexión en Google Maps**, para que la guía funcione aunque se quede sin datos.
3.  **El turista puede ubicarse en la ciudad con el dibujo de zonas.** Al tocar el dibujo, cada zona se pinta de un color y muestra una explicación corta. Las zonas son: Barra Norte, Barra Sul, Av. Atlântica (la playa), Av. Brasil (la zona comercial), 3ª, 4ª y 5ª Avenida, y la Av. Central, donde empieza la numeración (pares hacia Barra Sul, impares hacia Barra Norte). El dibujo es solo informativo: no se conecta con la búsqueda de buses.
4.  **El turista puede armar un pedido y mandarlo en menos de 2 minutos:** elegir excursiones o entradas, el día y la cantidad de personas, y enviarlo por WhatsApp con un mensaje ya escrito y completo.
5.  **El autor puede cambiar precios, encuentros, cancelaciones y frecuencias de bus desde el celular, sin tocar código**, y el cambio aparece en la página sin publicar una versión nueva.
6.  **La página carga y se puede usar en un celular básico con datos móviles lentos.** El número concreto se fija en el plan técnico.
7.  **Costo fijo mensual: cero.** La primera versión no paga hosting, dominio ni servicios. Los anuncios en Meta Ads son un gasto variable aparte, con un tope que define el autor.

## Fuera de alcance (lo que NO hace la primera versión)

*   **No cobra.** No hay pagos online ni guarda datos de tarjetas. El pago se arregla por WhatsApp.
*   **No tiene mapa geográfico ni usa el GPS del celular.** Sí tiene un dibujo esquemático de zonas, solo para orientarse. El camino hasta la parada lo calcula Google Maps, fuera de la página.
*   **No muestra horarios exactos de bus.** Muestra cada cuánto pasa cada línea, y para el detalle manda a la app oficial.
*   **No calcula rutas por su cuenta.** Solo muestra, para cada destino, la línea, sus paradas principales y su frecuencia, y le pasa a Google Maps la ubicación de la parada. No cubre lugares fuera de esos 7 destinos.
*   **No muestra el bus en tiempo real.** Para eso, manda a la app oficial de BC Bus.
*   **No tiene tiendas asociadas.**
*   **No tiene cuentas de usuario** ni login, ni guarda datos personales del turista en un servidor.
*   **No hay bot**: los mensajes los contesta el autor.
*   **No está en inglés ni en portugués completo.** Solo en español, con frases en portugués.
*   **No tiene dominio propio**: se publica en una dirección gratuita.
*   **No muestra coordinadores de otras empresas** (Sulway u otros receptivos): solo la ficha del autor.
*   **No usa la marca SulWay**, ni su logo, ni sus colores, ni su código.
*   **No es una app instalable** (PWA). Puede serlo más adelante.

## Preguntas abiertas

*   **Líneas y paradas por destino:** para cada uno de los 7 destinos, qué línea lo lleva y cuáles son sus paradas principales, con su ubicación en Google Maps. Lo arma el autor, que conoce la calle. Hay que confirmar cómo se llega a Cristo Luz y al acuario, que la página de BC Bus no menciona. A Praia Brava llega la línea Violeta (dato del autor). La página de BC Bus dice que la Violeta termina en "Praia dos Amores": hay que anotar dónde se baja el turista y si le queda una caminata hasta Praia Brava.
*   **Frecuencias vigentes:** el autor carga el texto de frecuencia de cada línea y lo mantiene al día. Falta confirmar que las frecuencias siguen valiendo en temporada.
*   **Contador de visitas:** ¿qué servicio gratuito y sin cookies se usa?
*   **Tope de gasto en Meta Ads** para conseguir turistas para la prueba.
*   **Grupo de WhatsApp:** ¿alcanza con avisar en la nota de seguridad que los teléfonos quedan a la vista, o conviene otra forma de grupo?
*   **Datos que tiene que conseguir el autor:** el acuerdo con Sulway, las tarifas de agencia de las atracciones, la copia de la planilla de Sulway (solo el catálogo), sus fotos y una foto propia para la ficha.

## Recorridos principales del turista

### Recorrido 1: Ir a un destino en bus

*   **Dado:** un turista alojado en el hotel Gracher que quiere ir a Praia Brava, con el link de la página en el celular.
*   **Cuando:** abre la sección de buses y elige el destino "Praia Brava".
*   **Entonces:** ve arriba de todo que el bus es gratis; ve qué línea tomar, que la parada está sobre la Av. Atlântica, y cada cuánto pasa. Toca "Cómo llegar" en esa parada, y se abre Google Maps con la ruta a pie desde el hotel hasta la parada, el camino y la distancia. Camina hasta la parada y toma el bus sin preguntarle a nadie. Si quiere ver dónde viene el bus, tiene un link a la app oficial.

### Recorrido 2: Orientarse en la ciudad

*   **Dado:** un turista que llegó ayer y no entiende cómo está armada BC.
*   **Cuando:** abre el dibujo de zonas y toca la franja de la Av. Brasil.
*   **Entonces:** la zona se pinta de color y aparece una explicación corta: "Av. Brasil: la zona comercial, paralela a la playa". Toca la Av. Central y ve que ahí empieza la numeración: pares hacia Barra Sul, impares hacia Barra Norte. Con eso entiende en qué parte de la ciudad está su alojamiento.

### Recorrido 3: Armar un pedido de excursiones

*   **Dado:** un turista que ya está en BC y quiere ir al barco pirata a Bombinhas y al Cristo Luz.
*   **Cuando:** agrega las dos cosas al carrito, elige el día y cuántos adultos y chicos van, y toca "Enviar pedido por WhatsApp".
*   **Entonces:** se abre WhatsApp con un mensaje para el autor que lista cada cosa con su día y la cantidad de personas. El turista solo toca enviar. El autor responde con el precio final y cómo pagar.

### Recorrido 4: Sumarse a un encuentro

*   **Dado:** un turista que viaja solo y quiere conocer gente.
*   **Cuando:** mira la agenda de encuentros, lee junto al botón que en el grupo todos ven su número, y toca el link al grupo de WhatsApp.
*   **Entonces:** pide entrar al grupo, donde están todos los que se sumaron; el autor lo aprueba. En el grupo la gente habla, propone puntos de encuentro y arma salidas juntos. El turista ve la ficha del autor y la nota de seguridad, y va al encuentro en un lugar público. Si un encuentro se cancela, lo ve marcado en la página y avisado en el grupo.

### Recorrido 5: Hablar con alguien en portugués

*   **Dado:** un turista en el bus o en un restaurante que no sabe cómo decir algo.
*   **Cuando:** abre la sección de frases y busca la situación ("En el bus", "Comiendo"…).
*   **Entonces:** encuentra la frase en portugués y la pronunciación escrita, y la lee en voz alta o le muestra la pantalla a la otra persona.

--------------------------------------------------------------------------------

*Redactado con EGM*
