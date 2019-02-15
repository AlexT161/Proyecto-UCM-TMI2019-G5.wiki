# Documento de Propuesta - ARMenú
### Tecnologías Multimedia e Interacción
## **Integrantes - Grupo 5**

Santiago Bermúdez Fortes

John Alexander Torres Rivera

Andrea Leonetti

Simone Zaccariello

## ¿Por qué es interesante este proyecto?
Este proyecto significa un reto por las siguientes razones:
1. La oportunidad de trabajar con herramientas y tecnologías que no conocemos, lo cual nos dará la oportunidad de desarrollar habilidades nuevas y reforzar las que ya tenemos, algo muy demandado en el mercado laboral.
2. La planeación de proyectos siempre es una debilidad en todas las empresas, así que el hecho de tener que desarrollar un proyecto en equipo junto con el resto de deberes que tenemos en nuestras vidas académicas, personales y profesionales en el día a día nos obligará a organizarnos lo mejor posible para poder sacar adelante el proyecto.
3. Hacer énfasis en la parte multimedia de la programación, ya que, como ingenieros, solemos dejarla de lado al momento de programar y no tener muy en cuenta lo que se le presenta al usuario, y esto es una parte muy importante de los productos que se comercializan ya que los ayuda a destacarse de los demás, por lo que conocer y resolver problemas en este lado del producto será muy enriquecedor.

## Motivación
Muchas veces, cuando uno visita una ciudad nueva o simplemente está paseando fuera de casa, tiene que elegir un lugar para comer y esto suele ser tedioso al tener que ver la oferta de los restaurantes cercanos uno por uno. Esto lo hacemos entrando al local y preguntando por la carta. Incluso hay restaurantes que tienen la carta fuera del local para mostrarla a los comensales, pero suele suceder que hay mucha gente alrededor de ella, por lo que no podemos verla bien o verla con calma.

Nuestra propuesta es desarrollar una aplicación para Android que ayude a resolver este problema y la forma de hacerlo será la siguiente: tomar una foto de la fachada del lugar donde aparezca el letrero con el nombre del local. Una vez que tengamos la foto, poder analizarla y extraer el título del texto y así poder saber cuál es el nombre del restaurante en cuestión. Una vez conociendo el nombre del local podemos buscar el menú en Internet en los sitios web especializados en restaurantes y obtenerlo, para después mostrarlo en una carta diseñada por nosotros con la ayuda de Realidad Aumentada, haciendo el proceso de elegir donde comer más amigable y entretenido para el usuario.

Además de esto, el hecho de intentar integrar tecnologías móviles, Realidad Aumentada y librerías de Machine Learning es muy interesante.

## Descripción

## Funcionalidades:
1. Tomar una foto del letrero/fachada de un restaurante con el móvil.
2. La aplicación analizará la foto y, con la ayuda de un algoritmo de Machine Learning, extraer el texto del título.
3. Una vez obtenido el texto, buscar la información de su menú en las APIs de las aplicaciones que contienen información de los locales.
4. Desplegar un layout atractivo del menú con la ayuda de Realidad Aumentada para el usuario.

# Tecnologías empleadas:
1. Java para programar la aplicación en Android.
2. Utilizar el API de Google Vision para analizar la foto y obtener el texto.
3. Alguna API para obtener el contenido del menú, las opciones son Yelp, Foursquare, The Fork, por mencionar algunas.
4. Tecnología de Realidad Virtual para Android, probablemente ARCore.

# Planificación:
1. Crear la aplicación de Android e integrarla con Google Vision y corroborar funcionamiento. (1ra semana de marzo)
2. Apoyarse de una API con información de locales para poder sacar la información del menú. (3ra semana de marzo)
3. Diseñar un Layout atractivo para poder crear la carta del menú con ARCode. (2 semana de abril)
4. Probar la aplicación en un entorno real. (4 semana de abril)

# Análisis de Riesgos:
Riesgo alto:

Qué la dificultad del proyecto sea muy alta

Probabilidad: baja, debemos tener la capacidad de hacerlo.

Riesgo medio:

Que no nos organicemos bien con el resto de los deberes.

Probabilidad: alta, tendremos que apoyarnos en las herramientas de planificación y apegarnos al plan de desarrollo.

Riesgo medio:

Que las tecnologías que hayamos elegido no interactúen como esperamos.

Probabilidad: media, tendremos que trabajar desde ya para corroborar sí se pueden usar esas tecnologías y sino proponer otras.

Riesgo medio:

Que el texto de las imágenes no sea legible o contenga más texto del necesario (por ejemplo un slogan), que haga más difícil encontrar el restaurante en las APIs propuestas.

Probabilidad: media, en todo caso podríamos apoyarnos de la ubicación del local para poder obtener la información del restaurante.

En principio el proyecto parece ser realizable.