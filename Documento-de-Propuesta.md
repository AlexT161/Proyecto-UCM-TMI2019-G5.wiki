# ARMenú
## **Integrantes - Grupo 5**

Santiago Bermúdez Fortes

John Alexander Torres Rivera

Andrea Leonetti

Simone Zaccariello

# Motivación
Muchas veces, cuando uno visita una ciudad nueva o simplemente está paseando fuera de casa, tiene que elegir un lugar para comer y esto suele ser tedioso al tener que ver la oferta de los restaurantes cercanos uno por uno (sobre todo si te mueves en un grupo grande); normalmente esto se realiza entrando al local y preguntando por la carta. Incluso hay restaurantes que tienen la carta fuera del local para mostrarla a los comensales, pero suele suceder que hay mucha gente alrededor de ella, por lo que no se puede observar bien o con calma.

Nuestra propuesta es desarrollar una aplicación para Android que ayude a resolver este problema y la forma en la que funcionará nuestra aplicación será la siguiente:
Tomar una foto de la fachada del lugar donde aparezca el letrero con el nombre del local; una vez que tengamos la foto, analizarla para extraer el título del texto y así poder saber cuál es el nombre del restaurante en cuestión. Con esta información podemos buscar el menú en Internet en los sitios web especializados en restaurantes y convertirlo en formato texto para después mostrarlo en una carta diseñada por nosotros con la ayuda de Realidad Aumentada, haciendo el proceso de elegir donde comer más amigable y entretenido para el usuario.

Además de esto, el hecho de intentar integrar tecnologías móviles, Realidad Aumentada y librerías de Machine Learning es muy interesante.

# ¿Por qué es interesante este proyecto?
Este proyecto significa un reto por las siguientes razones:
1. La oportunidad de trabajar con herramientas y tecnologías que no conocemos, lo cual nos permitirá desarrollar habilidades nuevas y reforzar las que ya tenemos, algo muy demandado en el mercado laboral.
2. La planeación de proyectos siempre es una debilidad en todas las empresas, así que el hecho de tener que desarrollar un proyecto en un equipo interdisciplinar (2 Ingenieros Informáticos Italianos, 1 Ingeniero Informático Mexicano y 2 Ingeniero Mecatrónico Colombiano) junto con el resto de practicas y proyectos que tenemos en nuestras vidas académicas, personales y profesionales en el día a día nos obligará a organizarnos de la mejor manera posible para poder sacar adelante el proyecto.
3. Hacer énfasis en la parte multimedia de la programación, ya que, como Ingenieros Informáticos, solemos dejarla de lado al momento de programar y no tener muy en cuenta el resultado final hacia el usuario; y esto es una parte esencial de los productos que se comercializan ya que los ayuda a destacarse entre los demás, por lo que conocer y resolver problemas en este lado del producto será muy enriquecedor para nuestra carrera profesional.

# Descripción

La descripción explicada en el paso anterior sería la funcionalidad inicial de nuestra aplicación (la cual se presentará al finalizar el proyecto); luego podremos generar ampliaciones como comparar cartas de diferentes restaurantes donde esté la captura realizada, añadir comentarios y experiencias de los usuarios, incluir videos con las opiniones de los usuarios, incluir el menú en realidad aumentada para el restaurante que lo demande...

## Funcionalidades:
1. Tomar una foto del letrero/fachada de un restaurante con el móvil.
![](https://www.foodieandtraveler.com/wp-content/uploads/2017/05/Fachada-Restaurante-Salao-Melao.jpg)
![](https://www.eladerezo.com/wp-content/uploads/2009/03/fachada-del-restaurante-casa-duque-933x700.jpg)
![](https://i.ibb.co/MPm5Xgw/Smartphone-Foto-Restaurante.png)

2. La aplicación analizará la foto y, con la ayuda de un algoritmo de _Machine Learning_, extraer el texto del título.
![](https://i.ibb.co/TvGBNk9/Smartphone-Foto-Restaurante2.png)
3. Una vez obtenido el texto, buscar la información de su menú en las APIs de las aplicaciones que contienen información de los locales.
4. Desplegar un layout del menú atractivo para el usuario con la ayuda de Realidad Aumentada.
![](https://i.ibb.co/xDSTwSB/Smartphone-Layout-Menu.png)


## Tecnologías empleadas:
1. Java para programar la aplicación en Android.
2. Utilizar el API de Google Vision para analizar la foto y obtener el texto.
3. Alguna API para obtener el contenido del menú; las opciones son Yelp, Foursquare, The Fork, por mencionar algunas.
4. Tecnología de Realidad Virtual para Android, probablemente ARCore.

# Planificación:
## Tareas e Hitos:
1.1 Elaboración del documento de propuesta (25 de Febrero) - John y Santiago

1.2 Presentación de la propuesta (28 de Febrero) Andrea y Simone

2.1 Interactuar con Google Vision para conocer su funcionamiento y alcance. (1 de marzo) - Todos

2.2 Interactuar con tutoriales de Android para familiarizarse con el entorno de desarrollo para conocer su funcionamiento y alcance. (8 de marzo) - Todos

2.3 Crear la aplicación de Android e integrarla con Google Vision y corroborar funcionamiento. (15 de marzo) - Todos

2.4 Trabajar con las APIs para saber cual se adapta a nuestros objetivos (22 de marzo) - Todos

2.5 Presentación del prototipo (28 de Marzo) - Todos

3. Apoyarse de una API con información de locales para poder sacar la información del menú. (4 de abril) - Todos

4. Diseñar un Layout atractivo para poder crear la carta del menú con ARCode. (12 de abril) - Todos

5. Probar la aplicación en un entorno real. (26 semana de abril) - Todos

6. Corrección de errores y entrega del proyecto (12 de Mayo).- Todos

7. Presentación final del proyecto (13 y 16 de Mayo) - Todos

## Análisis de Riesgos:
**Riesgo alto:**

Que la dificultad del proyecto sea muy alta.

Probabilidad: baja, debemos tener la capacidad de hacerlo.

Solución: organizarse bien desde un inicio y buscar dividir las tareas y objetivos a corto, mediano y largo plazo.

**Riesgo medio:**

Que no nos organicemos bien con el resto de los proyectos y compromisos.

Probabilidad: alta, tendremos que apoyarnos en las herramientas de planificación y apegarnos al plan de desarrollo.

Solución: organizarse bien desde un inicio y buscar dividir las tareas y objetivos a corto, mediano y largo plazo.

**Riesgo medio:**

Que las tecnologías que hayamos elegido no interactúen como esperamos.

Probabilidad: media, tendremos que trabajar desde ya y documentarnos lo suficiente para corroborar si se pueden usar esas tecnologías, de lo contrario usar otras.

Solución: tener varias opciones en caso de contingencia por si llegara a ser que algo no nos funcione.

**Riesgo medio:**

Que ninguna API se adapte a nuestros requisitos/desarrollo

Probabilidad: media, buscar soluciones alternativas.

Solución: en todo caso se propone crear una base de datos con información _dummy_, cambiando el _plan de negocio_ donde ahora los locales se registrarían a nuestro servicio y darnos la información de su menú, y no nosotros los que tengamos que obtener los datos de internet.

Otra solución es hacer Web Scrapping, lo cual nos permitiría descargar el HTML de una página de internet y después buscar en el código lo que nos interese.

**Riesgo bajo:**

Que algún miembro del equipo no trabaje lo suficiente y esto provoque que la carga de trabajo en los demás compañeros aumente.

Probabilidad: baja, somos un equipo comprometido, con la motivación necesaria y suficiente para aprender del proyecto aportando el conocimiento y la experiencia de cada uno.

En principio el proyecto parece ser realizable.

Solución: En caso de que algún miembro del equipo no trabaje o deserte de la asignatura, el resto de los miembros tendremos que redoblar esfuerzos.

# Referencias:
## Ejemplos de cartas:
![](https://image.freepik.com/free-vector/restaurant-menu-template_23-2147510410.jpg)
![](https://image.freepik.com/free-vector/editable-restaurant-menu-template_23-2147494314.jpg)
## Sitios para extracción de información:
[La fourchette SAS].(2019).El Tenedor[online].Disponible en: [https://www.eltenedor.es/ciudad/madrid/328022](https://www.eltenedor.es/ciudad/madrid/328022) (Ingresado: 21 Feb 2019)

[Foursquare]. (2009). Foursquare[online]. Disponible en: [https://developer.foursquare.com](https://developer.foursquare.com) (Ingresado: 21 Feb 2019)

[Yelp!]. (2004). Yelp![online]. Disponible en: [https://www.yelp.com/developers](https://www.yelp.com/developers) (Ingresado: 21 Feb 2019)

[TripAdvisor]. (2000). TripAdvisor[online]. Disponible en: [https://developer-tripadvisor.com/content-api/](https://developer-tripadvisor.com/content-api/) (Ingresado: 21 Feb 2019)

## API de Machine Learning
[Google Vision]. (2019). [cloud.google.com](https://cloud.google.com/vision/?hl=es) (Ingresado: 21 Feb 2019)

## Web Scrapping Java
[JSoup]. (2009). [https://jsoup.org/cookbook/extracting-data/dom-navigation](https://jsoup.org/cookbook/extracting-data/dom-navigation) (Ingresado: 21 Feb 2019)

## Posible mejora
[neosentec]. (2016, Septiembre 19). Foodpix - cartas con realidad aumentada para restaurantes y hoteles[archivo de vídeo]. Disponible en:
[https://www.youtube.com/watch?v=m7Ll1jzJZZ8&vl=es](https://www.youtube.com/watch?v=m7Ll1jzJZZ8&vl=es)