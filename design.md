# Umbral

Cuaderno visual para leer arquitectura a pie de calle. La portada introduce una mirada y cada artículo propone un ejercicio que se puede repetir en el barrio.

## Dirección de arte

Combina el ritmo de una revista impresa con la composición espaciosa de las portadas de producto de Apple. Da prioridad a una sola fotografía en portada. Alterna la escala de los titulares con pies de foto pequeños y conserva las líneas finas para separar secciones.

Usa papel marfil (#f6f5f0), tinta oscura (#232621) y terracota (#983b26). Reserva el terracota para palabras destacadas, categorías y estados de interacción. Compón los títulos en Instrument Serif y el cuerpo en DM Sans, con alternativas Georgia y Arial.

## Estructura reutilizable

Mantén cabecera, navegación, contenido principal y pie. Dentro de main, separa portada, colección de artículos y nota editorial complementaria. Para añadir una lectura, duplica un article, asigna un identificador único y enlázalo desde el desplegable Lecturas.

La anchura de escritorio varía entre 1000 y 2000 px. Por debajo de 1000 px el contenedor ocupa el espacio disponible. Flexbox distribuye las columnas, la navegación y el pie. A 760 px se apilan la portada y los artículos. Usa px para límites de página, rem y em para tipografía y controles, y proporciones para imágenes. Ajusta la paleta desde :root.

## Interacción y accesibilidad

El patrón de menú CSS3 combina una lista desplegable con estados de puntero y foco. Usa details y summary nativos para abrirlo con teclado o pantalla táctil. Escape lo cierra y devuelve el foco. Conserva el enlace de salto al contenido, un texto alternativo descriptivo por imagen y los nombres accesibles de los enlaces con icono. El acceso fijo inferior derecho regresa a la cabecera.

## Fotografías

Los recortes son de presentación mediante object-fit. Los archivos proceden de Wikimedia Commons.

- Fachada del Palazzo della Civiltà Italiana, fotografía de Julian Lupyan. [Original](https://commons.wikimedia.org/?curid=175885797) · [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- Interior del Panteón de Roma, fotografía de NormanB. [Original](https://commons.wikimedia.org/?curid=7754908) · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- Pórtico del santuario de San Luca, fotografía de Ввласенко. [Original](https://commons.wikimedia.org/?curid=57810107) · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
