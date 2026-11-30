---
title: "Una portada para la casa"
subtitle: "Cómo monté un panel de inicio para todos los servicios de la red doméstica, y el día que dos certificados con el mismo nombre me dejaron fuera."
date: 2026-11-30
author: "EA1PYM"
layout: "post"
url: "/p/panel-de-inicio/"
image: "img/post-bg.jpg"
tags: ["homepage", "homelab", "caddy", "proxmox", "certificados", "self-hosting"]
categories: ["Redes"]
draft: false
---

## Veinte direcciones en la cabeza

Una red doméstica crece como crecen los trasteros: nadie decide llenarlos, simplemente un día ya no cabe nada. Primero fue el router. Luego la Raspberry con la estación meteorológica, el Home Assistant, el bloqueador de publicidad, el NAS, el hipervisor, el gestor de fotos, la aplicación de finanzas, la de las clases, las interfaces de los agentes de IA. Cada uno con su dirección, su puerto y, en el mejor de los casos, un marcador en el navegador del ordenador que no estaba usando en ese momento.

Durante un tiempo la memoria hizo de índice. Sabía que el hipervisor respondía en un puerto raro, que el NAS no usaba el puerto de fábrica y que la cámara del aula solo se veía pasando por la VPN. Funcionaba mientras me acordaba. Hasta que un día, en un foro, vi la captura de un panel de inicio: una sola página con todos los servicios de una casa, agrupados, con su icono y su estado. Decidí que quería uno.

## Homepage, la portada

Hay varios proyectos que hacen esto. Elegí [Homepage](https://gethomepage.dev), de código abierto, por tres motivos. Se configura con ficheros YAML, que se pueden versionar, copiar y revisar como cualquier otro texto. Es estático en lo esencial: no tiene base de datos ni usuarios propios, lo que reduce mucho lo que puede salir mal. Y tiene *widgets*, pequeñas integraciones que consultan la API de cada servicio y enseñan un par de datos útiles junto al enlace.

La organización de la página acabó siendo un mapa de la casa más que una lista de enlaces:

- **Infraestructura**: el hipervisor, el router, la controladora wifi, el NAS.
- **Red y seguridad**: el DNS con bloqueo de publicidad, el proxy inverso, los extremos de la VPN.
- **Casa**: en tres columnas, domótica, clima y meteo, y multimedia.
- **Agentes**: las interfaces de los asistentes de IA que administran la red, de los que hablé en [otro artículo](/p/dos-agentes-y-un-cerrojo/).
- **Media**: el gestor de fotos.
- **Negocio**: las aplicaciones del pequeño negocio familiar que también vive en este servidor.

Ordenarlo así tuvo un efecto que no esperaba: por primera vez veía la red entera de un vistazo, y algunas cosas sobraban. Un monitor de disponibilidad que llevaba un tiempo parado sin que nadie lo echara de menos se desinstaló pocos días después.

## Dónde vive

La primera decisión no fue técnica sino de casa: en qué máquina ponerlo. La opción más limpia era un contenedor propio en el hipervisor, pequeño y aislado, que no compartiera nada con nadie. La más práctica era el contenedor donde ya viven los agentes, que ya tenía un proxy con HTTPS, certificados y copia de seguridad nocturna.

Elegí la práctica, sabiendo lo que implicaba. Ese contenedor guarda claves de acceso a otras máquinas, así que el panel tenía que entrar sin ampliar lo que un atacante podría alcanzar desde ahí. Las reglas fueron tres. Homepage escucha solo en la interfaz local del contenedor, y lo único que habla con el exterior es el proxy, con HTTPS y contraseña. Las pocas credenciales que usan los widgets son de solo lectura y viven en un fichero de entorno con permisos 600, fuera del directorio de configuración. Y el contenedor solo acepta conexiones al panel desde la red de casa o la VPN.

Hubo una sorpresa de recursos. Homepage se compila al instalarse, y la compilación necesita bastante más memoria que el programa en marcha. El contenedor tenía la swap al 94 %, así que lo subí temporalmente a 6 GB para compilar y lo dejé luego en 4. Es el tipo de detalle que no sale en ninguna guía y que se descubre cuando la instalación muere a medias sin explicar por qué.

## Un nombre para cada cosa

Un panel de enlaces solo es cómodo si los enlaces son legibles. Nadie quiere ver una dirección IP con un puerto de cinco cifras. Así que cada servicio tiene un nombre en el DNS local de casa, el mismo que bloquea la publicidad, y el proxy de cada máquina responde por ese nombre con un certificado de su propia autoridad interna. El panel tiene el suyo, corto y fácil de escribir en el móvil.

La autoridad interna la gestiona Caddy, el servidor web que hace de proxy, con su modo `tls internal`: genera una raíz propia, firma con ella los certificados de los servicios y los renueva solo. Basta con instalar esa raíz una vez en cada dispositivo de casa para que el candado salga en verde. Funciona tan bien que uno se olvida de que existe, que es exactamente lo que acabó pasando.

## El día que no pude entrar

Una tarde, Firefox se negó a abrir el panel. No era el aviso habitual de certificado desconocido, el que se salta con un clic, sino un error seco: `SEC_ERROR_BAD_SIGNATURE`, la firma no cuadra. Lo raro es que solo pasaba en una de las sesiones de usuario del ordenador. En la otra, el panel abría sin problema.

La causa tardó un rato en aparecer, y cuando apareció tenía algo de comedia de enredo. En casa había para entonces dos Caddy con autoridad interna: el del contenedor del panel y el de la aplicación de finanzas, montada semanas después. Los dos se habían creado con los valores por defecto, así que sus autoridades se llamaban exactamente igual, letra por letra. Pero cada una tenía sus propias claves, porque cada Caddy había generado las suyas.

Firefox, como muchos otros programas, guarda en caché los certificados intermedios que va viendo y los busca por nombre. Al visitar la aplicación de finanzas había guardado su intermedio. Al volver al panel, encontró un intermedio con el nombre esperado, intentó verificar la firma con él y falló, porque era el de la otra casa. Dos hermanos gemelos con distinta huella dactilar, y un portero que solo mira la cara.

La solución fue dar a cada autoridad un nombre propio. En el panel bastó con cambiar el nombre del intermedio, manteniendo la raíz que ya estaba instalada en todos los dispositivos. A la aplicación de finanzas, que era la recién llegada, le di una autoridad nueva y completa, con nombre propio, y hubo que instalar su nueva raíz en los dispositivos. Los dos cambios se hicieron con un script de aplicar y otro de volver atrás, y con copia previa de las claves.

De aquello quedó una regla que ahora sigo con cada servicio nuevo: **cada autoridad interna, con un nombre que diga de quién es.** Los nombres por defecto son cómodos hasta el día en que hay dos.

## Widgets con datos de casa

Lo que convierte una página de enlaces en un panel son los widgets. Uso pocos, y todos con credenciales de solo lectura. El del gestor de fotos enseña cuántas fotos y vídeos hay y cuánto ocupan, con una clave de API que solo permite leer estadísticas.

El que más me gusta es el del tiempo. Homepage trae uno genérico que consulta un servicio meteorológico de Internet, y al principio lo usaba, hasta que me di cuenta de que estaba configurado para otra ciudad. Pero en casa hay una estación meteorológica propia, conectada a una Raspberry que publica sus datos cada cinco minutos en un fichero JSON. Homepage tiene un tipo de widget que lee cualquier API y enseña los campos que se le indiquen. Así que la tarjeta del tiempo del panel enseña ahora los datos de mi propia estación, y no los de otra ciudad.

## La puerta que no se abría

Hubo un último enlace rebelde: el de la interfaz web de uno de los agentes de IA. Al pulsarlo desde el panel, pedía autenticarse aunque la sesión estuviera abierta en otra pestaña.

La explicación estaba en la cookie de sesión de esa interfaz, marcada como `SameSite=Strict`. Es una protección razonable: el navegador no la envía cuando se llega a la página desde otro sitio, para evitar que una web maliciosa use la sesión de otra. El problema es que, para el navegador, el panel es otro sitio. Y como el acceso a esa interfaz se hace con un enlace que lleva un token, y el token cambia cada vez que el servicio se reinicia, no bastaba con guardarlo en el panel.

La solución fue una página intermedia. Cada vez que el servicio arranca, un pequeño servicio de systemd lee el token vigente y genera una página HTML que redirige a él. El proxy la sirve detrás de la misma contraseña que protege la interfaz. El panel enlaza a esa página, el navegador llega a ella con una navegación directa y la cookie viaja como debe. Es un problema que tardé más en entender que en arreglar.

## Cambios con red

El panel se ha ido ampliando a medida que la casa crecía, y ninguna de esas ampliaciones se hizo editando la configuración a mano en el servidor. Cada cambio es un script que, sin argumentos, enseña qué va a cambiar y no toca nada. Con `--aplicar`, hace una copia de la configuración actual, aplica el cambio, valida que el YAML sigue siendo correcto y deja anotado qué hizo. Las copias se guardan fuera del directorio de configuración, para que una reinstalación no se las lleve por delante.

Parece excesivo para un panel de enlaces, y probablemente lo es. Pero es el mismo hábito que uso en el router o en Home Assistant, y un hábito solo es un hábito si se aplica también a lo pequeño.

## Lo que aprendí por el camino

Un inventario es más útil que un mapa. Ordenar los servicios en un panel me obligó a saber qué tenía, dónde y para qué, y eso sirvió para retirar lo que sobraba antes que para encontrar lo que faltaba.

Los valores por defecto están pensados para una sola instancia. El choque de certificados no fue un fallo de Caddy ni de Firefox, sino de suponer que lo que funciona una vez funciona dos veces sin tocar nada.

Las protecciones de seguridad casi nunca son el problema, pero conviene entenderlas antes de saltárselas. La cookie que no viajaba tenía toda la razón para no viajar, y la solución fue darle un camino legítimo, no quitarle la protección.

## Por qué cuento esto

Porque es probablemente el proyecto más sencillo de todos los que tengo en casa, y aun así me ha enseñado cosas sobre certificados, cookies y despliegues que no habría aprendido de otra forma. Un panel de inicio no es imprescindible. Pero cada vez que lo abro en el móvil y veo la casa entera en una pantalla, con los datos de mi estación meteorológica en una esquina, tengo la sensación de que esta red, que empezó como un trastero, empieza a parecerse a una casa ordenada.
