---
title: "Entrenando a Claude y DeepSeek para que se lleven bien"
subtitle: "Qué es de verdad un agente de IA, qué no lo es, y cómo hacer que dos de ellos trabajen en la misma red doméstica sin pisarse ni romper nada."
date: 2026-11-30
author: "EA1PYM"
layout: "post"
url: "/p/dos-agentes-y-un-cerrojo/"
image: "img/post-bg.jpg"
thumbnail: "img/agentes/mini.jpg"
tags: ["ia", "agentes", "homelab", "proxmox", "home-assistant", "seguridad"]
categories: ["Redes"]
draft: false
---

## La noche de los dos reinicios rotos

Una noche de principios de noviembre, Home Assistant se reinició dos veces seguidas. No hubo corte de luz ni actualización automática. Lo reinició una inteligencia artificial que estaba montando un proxy inverso, y uno de esos reinicios se llevó por delante un cambio que otra inteligencia artificial, en otra ventana, acababa de hacer en la misma máquina. Ninguna de las dos sabía que la otra existía. Yo sí lo sabía, pero nadie se lo había dicho a ellas.

No se rompió nada importante, pero el solapamiento de acciones hizo que la automatización que tengo para encender la caldera todas las mañanas, no saltase, y me levantase sin calefacción a 18 grados en casa. Llevaba semanas usando dos asistentes de IA para administrar la red de casa y ayudarme con mis cacharreos y cachibaches y los trataba como a dos herramientas. Por un lado Claude con la suscripción de 18€ y por otro DeepSeek en pago por uso mediante API con 5€ cargados. Eran, en realidad, dos operarios con acceso a las mismas máquinas, sin un turno asignado y sin forma de hablar entre ellos. 

En este artículo cuento cómo he hecho para que convivan y se lleven bien. Antes, sin embargo, conviene aclarar una palabra que se usa mucho y se entiende poco.

![Esquema del montaje: los dos agentes en su contenedor, la carpeta compartida con el cerrojo y el nivel de permiso de cada máquina.](/img/agentes/esquema.jpg)

## Qué es (y qué no es) un agente

La palabra *agente* se ha estirado tanto que ya cubre casi cualquier cosa que lleve IA dentro. A mí me ha resultado útil separar tres niveles, porque cada uno se diseña, se vigila y se paga de forma distinta.

El primero es la **automatización** de toda la vida. Reglas fijas: si pasa esto, haz aquello. Una automatización de Home Assistant que enciende una lámpara a las nueve y cuarto, un temporizador de systemd que ejecuta un script cada seis horas, una tarea de cron. No hay ninguna inteligencia, y esa es su mayor virtud: hace exactamente lo mismo cada vez, se puede leer de arriba abajo y no cuesta nada ejecutarla. Se implementa fácilmente. 

El segundo es el **flujo con un modelo dentro**. Sigue siendo un script que manda, con sus pasos fijos, pero en uno de ellos le pregunta algo a un modelo de lenguaje. En el [artículo sobre mis finanzas](/p/finanzas-autoalojadas-psd2/) conté uno: un proceso nocturno recoge los movimientos sin categoría y le pide al modelo una propuesta para cada uno. El modelo opina, pero no decide qué pasa después. Eso lo decide el script, que en última instancia, soy yo. 

El tercero es el **agente** propiamente dicho: un modelo de lenguaje metido en un bucle y con herramientas a su alcance. Recibe un objetivo («averigua por qué el sensor del baño ha dejado de informar»), decide qué comando ejecutar, lee el resultado, decide el siguiente y sigue así hasta terminar o hasta atascarse. La diferencia con los dos niveles anteriores es que el camino no está escrito de antemano. Lo elige el modelo sobre la marcha.

![Los tres niveles: automatización, flujo con IA dentro y agente.](/img/agentes/niveles.jpg)

Y una aclaración que a mí me costó interiorizar: un agente no está siempre encendido, vigilando la casa. Arranca cuando alguien lo despierta, sea una persona con un mensaje o un temporizador con una tarea, trabaja un rato y se detiene. Todo lo que funciona de verdad en automático en mi red, el aviso de precios, la sincronización de las inversiones, los recordatorios del móvil, son scripts y automatizaciones de los de siempre. Muchos los escribió un agente, eso sí, pero luego corren solos, sin tokens y sin criterio.

Esa es, de hecho, la primera regla que saqué de todo esto: **lo repetitivo se convierte en script; el agente se reserva para lo que exige criterio.** 

## Por qué dos

En casa trabajan dos agentes de proveedores distintos. Uno es Claude, con el que hago la mayor parte del trabajo de diseño y de diagnóstico. El otro es DeepSeek, que se paga por uso y, para muchas tareas, sale bastante más barato. Tener dos tiene además una ventaja que no esperaba: cuando uno propone un cambio delicado, el otro puede revisarlo con otros ojos. Son modelos distintos, entrenados de forma distinta, y no suelen equivocarse en los mismos sitios. En realidad los monté porque considero que los 18€ de Claude están desproporcionados para mis necesidades. Por ello he ido entrenando a DeepSeek con todo el contexto que doy a Claude. Cargándolo unicamente con 5€, voy comprobando si los procesos de inferencia y análisis que hace funcionan al nivel de Claude. Y debo decir que DeepSeek Flash v4.1 funciona muy bien con un consumo muy bajo... Así que el día de mañana si quiero dar de baja Claude, podría hacerlo sin problemas. 

## Una casa para los agentes

Al principio los dos vivían en mi ordenador (mac mini m4), que era también el que tenía las claves para entrar en todo lo demás. Funcionaba, pero mezclaba dos mundos que conviene tener separados, y además dependía de que el ordenador no se durmiera a mitad de una tarea. Me suele ocurrir que cuando llevo a mi hijo a Kárate, consulto con la app de Claude (o la web harness de DeepSeek) algún proceso o hilo abierto. 

Así que les hice una casa propia: un contenedor Linux dedicado en el servidor Proxmox de casa, sin privilegios, con su copia de seguridad nocturna como el resto. Dentro, cada agente tiene su propio usuario de Linux, sin sudo, y sus propias claves SSH. Así, en los registros de cada máquina se sabe quién entró, y si algún día hay que retirarle el acceso a uno, se borra su clave y el otro sigue trabajando.

Las claves no abren todas las puertas por igual. En el router, los agentes entran con un usuario de solo lectura: pueden consultar la configuración, las rutas o las reservas DHCP, pero no tocar nada. En el hipervisor tienen un token de auditor, que permite ver el estado de las máquinas virtuales y nada más. En Home Assistant entran con un usuario creado para ellos, nunca con el mío.

La interfaz web de DeepSeek corre detrás de un proxy con HTTPS y contraseña, y solo se puede abrir desde la red de casa o desde el móvil a través de la VPN (wireguard). Claude se maneja a distancia desde la aplicación, conectándose desde el propio contenedor. Ninguno de los dos tiene un puerto abierto a Internet.

Por último, los dos comparten una carpeta de trabajo, con la documentación de la red, las guías de cada servicio y un registro de cambios. Esa carpeta es la memoria del sistema. Los modelos no recuerdan nada entre una conversación y la siguiente, así que lo que no está escrito ahí, para ellos no ha pasado. 

## El cerrojo

Volvamos a la noche de los dos reinicios. Los dos agentes no pueden hablar entre ellos, pero comparten esa carpeta. La solución fue la más antigua posible: un fichero que hace de cerrojo. 

Mi versión es un fichero de texto en la raíz de la carpeta compartida. Antes de reiniciar o recargar Home Assistant, el router o cualquier otra máquina que afecte al resto, el agente lee el fichero. Si hay alguien trabajando en ese sistema, espera. Si no, escribe una línea con la hora, quién es, qué sistema va a tocar y para qué. Al terminar, borra su línea y apunta el cambio en el registro. Una línea de más de dos horas se considera abandonada, porque un agente que se corta a mitad de tarea no vuelve para limpiar.

No es un mecanismo a prueba de todo. Depende de que los dos agentes lo respeten, y lo respetan porque está en sus instrucciones, no porque nada les impida saltárselo. Pero es lo que se usa en cualquier equipo humano que comparte un entorno: una norma sencilla, escrita y fácil de cumplir.

## Permisos por niveles

El cerrojo evita que se pisen entre ellos. Para evitar que la líen por su cuenta hace falta otra cosa: decidir de antemano qué puede hacer cada uno sin preguntar.

Con Home Assistant lo dejé en tres niveles. Leer, consultar el historial y mandar una notificación de prueba es libre. Crear, editar o borrar automatizaciones necesita mi visto bueno, pero agrupado por lotes, para no tener que aprobar diez cosas sueltas, y siempre con una copia de seguridad previa y una entrada en el registro de cambios. Y hay una lista de cosas para las que hay que preguntar siempre, una por una: integraciones, complementos, actualizaciones, cualquier cosa que toque la red o el acceso desde fuera. La regla de fondo es simple: cuanto más difícil sea deshacer algo, más cerca tiene que estar una persona.

En el resto de máquinas apliqué la misma idea con otra herramienta. Los agentes no tienen sudo en ningún sitio. Cuando un cambio necesita permisos de administrador, el agente escribe el script, me explica qué hace y lo ejecuto yo. Es más lento, pero me obliga a leer lo que va a pasar.

## Lo que he aprendido por el camino

Un agente no sustituye a la documentación, de hecho la necesita. Cuanto mejor escrita está la carpeta compartida (qué hay en cada máquina, qué se decidió y por qué, qué está pendiente), mejor trabajan los dos. Ya sé que se repite por activa y por pasiva, pero es importante dar contexto cuando trabajamos con modelos de lenguaje. Yo recomiendo conectar micro y dar una buena parrafada incluyendo todo lujo de detalles. Y lo mejor es que esa documentación la mantienen en buena parte ellos mismos, porque es parte de sus instrucciones apuntar cada cambio. Mi red nunca ha estado tan bien documentada como ahora.

La verificación no es opcional. Un agente que dice «hecho» ha hecho algo, pero no necesariamente lo que le pedí. Pedir siempre la prueba (la salida del comando, el estado del servicio, la notificación que llega al móvil) cuesta poco y ha evitado más de un susto.

Los agentes se equivocan como se equivocaría un técnico nuevo, pero a más velocidad. Por eso la mayoría de las medidas de este artículo no tienen nada de específico para la IA. Son lo que haría cualquier responsable con un técnico recién llegado: usuarios separados, mínimo privilegio, copias antes de tocar, cambios registrados y una persona que aprueba lo irreversible (el man in the loop).

Y lo que más me ha sorprendido de todo: el trabajo más valioso de los agentes no ha sido el que hacen ellos, sino el que dejan hecho. Cada vez que algo se repite, el agente lo convierte en un script con su temporizador, y a partir de ahí ya no hace falta despertarlo. La IA es cara, lenta y variable. Un script es barato, rápido y siempre igual. El buen uso de un agente consiste, en buena medida, en que haga falta cada vez menos.

## Por qué cuento esto

Porque se habla mucho Instinct, de agentes de IA como si fueran empleados autónomos que trabajan solos mientras uno duerme, y casi nada de la parte aburrida que hace que funcionen: los permisos, los registros, el cerrojo, la copia de seguridad antes de tocar... Esa parte es la que más he disfrutado, y sospecho que es la que más se parece a lo que tendrá que resolver cualquier empresa que quiera meter agentes en sus sistemas. La tecnología es nueva, pero los problemas son los de siempre: quién puede tocar qué, cómo se entera uno de lo que ha cambiado y cómo se hace un roll back. Mi red doméstica es un laboratorio pequeño, pero los errores que he cometido en ella son de tamaño real, y prefiero haberlos cometido aquí, la verdad. Aunque ello suponga una bronca de mi familia cuando se despiertan sin calefacción una mañana jeje. 

## Próximos pasos

Leo que la gente a menudo pone agentes y subagentes a correr en paralelo realizando, observando o validando tareas de otros agentes, de forma recursiva. Tengo entendido que lo hacen como una estrategia para reducir el consumo de tokens, delegando en agentes con modelos más básicos tareas más sencillas, incurriendo así en menor consumo de modelos que gastan tokens de forma más virulenta. Vaya, que si quieres matar una mosca lo hagas con un matamoscas, y no con una raqueta de tenis. Mi objetivo proximo pasa por ello, pero intuyo que este tipo de estrategias funciona bien en procesos de escritura de código, y en tareas menos estructuradas, no es tan fácil de implementar. 
