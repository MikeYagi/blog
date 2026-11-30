---
title: "Dos agentes y un cerrojo"
subtitle: "Qué es de verdad un agente de IA, qué no lo es, y cómo hacer que dos de ellos trabajen en la misma red doméstica sin pisarse ni romper nada."
date: 2026-11-30
author: "EA1PYM"
layout: "post"
url: "/p/dos-agentes-y-un-cerrojo/"
image: "img/post-bg.jpg"
tags: ["ia", "agentes", "homelab", "proxmox", "home-assistant", "seguridad"]
categories: ["Redes"]
draft: false
---

## La noche de los dos reinicios

Una noche de principios de noviembre, Home Assistant se reinició dos veces seguidas. No hubo corte de luz ni actualización automática. Lo reinició una inteligencia artificial que estaba montando un proxy inverso, y uno de esos reinicios se llevó por delante un cambio que otra inteligencia artificial, en otra ventana, acababa de hacer en la misma máquina. Ninguna de las dos sabía que la otra existía. Yo sí lo sabía, pero nadie se lo había dicho a ellas.

No se rompió nada importante, pero el episodio me obligó a pensar algo que había ido posponiendo. Llevaba semanas usando dos asistentes de IA para administrar la red de casa, y los trataba como a dos herramientas. Eran, en realidad, dos operarios con acceso a las mismas máquinas, sin un turno asignado y sin forma de hablar entre ellos. En cualquier sala de máquinas eso tiene un nombre, y no es bueno.

Este artículo cuenta cómo lo resolví. Antes, sin embargo, conviene aclarar una palabra que se usa mucho y se entiende poco.

## Qué es (y qué no es) un agente

La palabra *agente* se ha estirado tanto que ya cubre casi cualquier cosa que lleve IA dentro. A mí me ha resultado útil separar tres niveles, porque cada uno se diseña, se vigila y se paga de forma distinta.

El primero es la **automatización** de toda la vida. Reglas fijas: si pasa esto, haz aquello. Una automatización de Home Assistant que enciende una lámpara a las nueve y cuarto, un temporizador de systemd que ejecuta un script cada seis horas, una tarea de cron. No hay ninguna inteligencia, y esa es su mayor virtud: hace exactamente lo mismo cada vez, se puede leer de arriba abajo y no cuesta nada ejecutarla.

El segundo es el **flujo con un modelo dentro**. Sigue siendo un script que manda, con sus pasos fijos, pero en uno de ellos le pregunta algo a un modelo de lenguaje. En el [artículo sobre mis finanzas](/p/finanzas-autoalojadas-psd2/) conté uno: un proceso nocturno recoge los movimientos sin categoría y le pide al modelo una propuesta para cada uno. El modelo opina, pero no decide qué pasa después. Eso lo decide el script, y al final, yo.

El tercero es el **agente** propiamente dicho: un modelo de lenguaje metido en un bucle y con herramientas a su alcance. Recibe un objetivo («averigua por qué el sensor del baño ha dejado de informar»), decide qué comando ejecutar, lee el resultado, decide el siguiente y sigue así hasta terminar o hasta atascarse. La diferencia con los dos niveles anteriores es que el camino no está escrito de antemano. Lo elige el modelo sobre la marcha.

Y una aclaración que a mí me costó interiorizar: un agente no está siempre encendido, vigilando la casa. Arranca cuando alguien lo despierta, sea una persona con un mensaje o un temporizador con una tarea, trabaja un rato y se detiene. Todo lo que funciona de verdad en automático en mi red, el aviso de precios, la sincronización de las inversiones, los recordatorios del móvil, son scripts y automatizaciones de los de siempre. Muchos los escribió un agente, eso sí, pero luego corren solos, sin tokens y sin criterio.

Esa es, de hecho, la primera regla que saqué de todo esto: **lo repetitivo se convierte en script; el agente se reserva para lo que exige criterio.** El agente es el fontanero, no la tubería.

## Por qué dos

En casa trabajan dos agentes de proveedores distintos. Uno es Claude, con el que hago la mayor parte del trabajo de diseño y de diagnóstico. El otro es DeepSeek, que se paga por uso y, para muchas tareas, sale bastante más barato. Tener dos tiene además una ventaja que no esperaba: cuando uno propone un cambio delicado, el otro puede revisarlo con otros ojos. Son modelos distintos, entrenados de forma distinta, y no suelen equivocarse en los mismos sitios.

También tiene un inconveniente evidente, que es la noche de los dos reinicios. Y otro menos evidente: no me fío de los dos por igual, ni de ninguno del todo. Un agente trabaja como un técnico muy rápido y con poca experiencia en *tu* instalación. Sabe mucho en general y casi nada en particular, y cuando le falta un dato tiende a suponerlo. Así que cualquier cambio de uno lo verifico, a veces con el otro, antes de darlo por bueno.

## Una casa para los agentes

Al principio los dos vivían en mi ordenador de trabajo, que era también el que tenía las claves para entrar en todo lo demás. Funcionaba, pero mezclaba dos mundos que conviene tener separados, y además dependía de que el ordenador no se durmiera a mitad de una tarea, cosa que pasó.

Así que les hice una casa propia: un contenedor Linux dedicado en el servidor Proxmox de casa, sin privilegios, con su copia de seguridad nocturna como el resto. Dentro, cada agente tiene su propio usuario de Linux, sin sudo, y sus propias claves SSH. Así, en los registros de cada máquina se sabe quién entró, y si algún día hay que retirarle el acceso a uno, se borra su clave y el otro sigue trabajando.

Las claves no abren todas las puertas por igual. En el router, los agentes entran con un usuario de solo lectura: pueden consultar la configuración, las rutas o las reservas DHCP, pero no tocar nada. En el hipervisor tienen un token de auditor, que permite ver el estado de las máquinas virtuales y nada más. En Home Assistant entran con un usuario creado para ellos, nunca con el mío.

La interfaz web de DeepSeek corre detrás de un proxy con HTTPS y contraseña, y solo se puede abrir desde la red de casa o desde el móvil a través de la VPN. Claude se maneja a distancia desde la aplicación, conectándose desde el propio contenedor. Ninguno de los dos tiene un puerto abierto a Internet.

Por último, los dos comparten una carpeta de trabajo, con la documentación de la red, las guías de cada servicio y un registro de cambios. Esa carpeta es la memoria del sistema. Los modelos no recuerdan nada entre una conversación y la siguiente, así que lo que no está escrito ahí, para ellos no ha pasado. Y para mí tampoco, porque al cabo de un mes yo tampoco me acuerdo.

## El cerrojo

Volvamos a la noche de los dos reinicios. Los dos agentes no pueden hablar entre ellos, pero comparten esa carpeta. La solución fue la más antigua posible: un fichero que hace de cerrojo.

En las líneas de ferrocarril de vía única del siglo XIX, el problema era el mismo con trenes en lugar de agentes: dos máquinas no podían estar a la vez en el mismo tramo. La solución tampoco era muy sofisticada. Había un objeto físico por tramo, y el maquinista solo podía entrar si lo llevaba en la mano. No había forma de que dos lo tuvieran a la vez.

Mi versión es un fichero de texto en la raíz de la carpeta compartida. Antes de reiniciar o recargar Home Assistant, el router o cualquier otra máquina que afecte al resto, el agente lee el fichero. Si hay alguien trabajando en ese sistema, espera. Si no, escribe una línea con la hora, quién es, qué sistema va a tocar y para qué. Al terminar, borra su línea y apunta el cambio en el registro. Una línea de más de dos horas se considera abandonada, porque un agente que se corta a mitad de tarea no vuelve para limpiar.

No es un mecanismo a prueba de todo. Depende de que los dos agentes lo respeten, y lo respetan porque está en sus instrucciones, no porque nada les impida saltárselo. Pero es lo que se usa en cualquier equipo humano que comparte un entorno: una norma sencilla, escrita y fácil de cumplir.

## Permisos por niveles

El cerrojo evita que se pisen entre ellos. Para evitar que la líen por su cuenta hace falta otra cosa: decidir de antemano qué puede hacer cada uno sin preguntar.

Con Home Assistant lo dejé en tres niveles. Leer, consultar el historial y mandar una notificación de prueba es libre. Crear, editar o borrar automatizaciones necesita mi visto bueno, pero agrupado por lotes, para no tener que aprobar diez cosas sueltas, y siempre con una copia de seguridad previa y una entrada en el registro de cambios. Y hay una lista de cosas para las que hay que preguntar siempre, una por una: integraciones, complementos, actualizaciones, cualquier cosa que toque la red o el acceso desde fuera. La regla de fondo es simple: cuanto más difícil sea deshacer algo, más cerca tiene que estar una persona.

En el resto de máquinas apliqué la misma idea con otra herramienta. Los agentes no tienen sudo en ningún sitio. Cuando un cambio necesita permisos de administrador, el agente escribe el script, me explica qué hace y lo ejecuto yo. Es más lento, pero me obliga a leer lo que va a pasar.

Para lo que se repite, prefiero darle al agente una herramienta estrecha que un permiso amplio. Un ejemplo es la aplicación web que gestiona las clases de un pequeño negocio familiar. En lugar de darle al agente acceso de administrador para desplegar cambios, tiene un único comando permitido que hace siempre lo mismo. Primero simula el despliegue y enseña qué ficheros cambiarían. Después empaqueta la versión actual como copia de seguridad, comprueba la sintaxis de cada fichero, despliega y lo anota todo en un registro. Si algo sale mal, se vuelve a la versión anterior con una sola orden. Antes de eso, cada cambio se prueba en una copia de la aplicación con una copia de la base de datos. El agente puede desplegar cuando quiera, pero solo de esa forma.

## Los secretos no se miran

La parte de la que menos se habla cuando se habla de agentes es la de los secretos. Un agente que administra una red está todo el día cerca de contraseñas, tokens y claves privadas, y todo lo que aparece en su terminal sale de casa: viaja al proveedor del modelo como parte de la conversación.

Lo aprendí con tres sustos pequeños. En el primero, un agente quiso comprobar que una clave de una integración estaba bien escrita en un fichero de configuración. Usó un comando que separaba cada línea por «dos puntos y espacio» para enseñar solo el nombre. Pero en esa línea faltaba el espacio, el comando no partió nada e imprimió la línea entera, secreto incluido. En el segundo, un token apareció en la lista de procesos del sistema, porque un programa lo recibía como argumento. En el tercero, al copiar una carpeta de trabajo de una máquina a otra, se coló una clave privada SSH que alguien había dejado allí.

En los tres casos la solución fue la misma: revocar y generar otro. Y en los tres saqué una regla que ahora está escrita en las instrucciones de los dos agentes. Para saber si un secreto existe se cuentan líneas, no se imprimen: la respuesta tiene que ser un número o un sí o un no. Nunca se lista un proceso con sus argumentos. Y en cualquier copia se excluyen de entrada los ficheros de claves y de entorno. Cualquier salida de terminal se considera publicada.

## Lo que aprendí por el camino

Un agente no sustituye a la documentación, la necesita. Cuanto mejor escrita está la carpeta compartida (qué hay en cada máquina, qué se decidió y por qué, qué está pendiente), mejor trabajan los dos. Y lo mejor es que esa documentación la mantienen en buena parte ellos mismos, porque es parte de sus instrucciones apuntar cada cambio. Mi red nunca ha estado tan bien documentada como ahora.

La verificación no es opcional. Un agente que dice «hecho» ha hecho algo, pero no necesariamente lo que le pedí. Pedir siempre la prueba (la salida del comando, el estado del servicio, la notificación que llega al móvil) cuesta poco y ha evitado más de un susto.

Los agentes se equivocan como se equivocaría un técnico nuevo, pero a más velocidad. Por eso la mayoría de las medidas de este artículo no tienen nada de específico para la IA. Son lo que haría cualquier responsable con un técnico recién llegado: usuarios separados, mínimo privilegio, copias antes de tocar, cambios registrados y una persona que aprueba lo irreversible.

Y lo que más me sorprendió: el trabajo más valioso de los agentes no ha sido el que hacen ellos, sino el que dejan hecho. Cada vez que algo se repite, el agente lo convierte en un script con su temporizador, y a partir de ahí ya no hace falta despertarlo. La IA es cara, lenta y variable. Un script es barato, rápido y siempre igual. El buen uso de un agente consiste, en buena medida, en que haga falta cada vez menos.

## Por qué cuento esto

Porque se habla mucho de agentes de IA como si fueran empleados autónomos que trabajan solos mientras uno duerme, y casi nada de la parte aburrida que hace que funcionen: los permisos, los registros, el cerrojo, la copia de seguridad antes de tocar. Esa parte es la que más he disfrutado, y sospecho que es la que más se parece a lo que tendrá que resolver cualquier empresa que quiera meter agentes en sus sistemas. La tecnología es nueva, pero los problemas son los de siempre: quién puede tocar qué, cómo se entera uno de lo que ha cambiado y cómo se vuelve atrás. Mi red doméstica es un laboratorio pequeño, pero los errores que he cometido en ella son de tamaño real, y prefiero haberlos cometido aquí.
