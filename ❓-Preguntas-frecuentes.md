# Preguntas frecuentes (FAQ)

### ¿Cual es la diferencia entre Partial y Shortcode?

* **Partial**

> **Uso:**  Úsalo para el Desarrollo de aplicaciones web y frameworks para incluir fragmentos reutilizables de plantillas.

> **Finalidad:** Este Ayuda a evitar la duplicación de código al reutilizar componentes en diferentes partes de la aplicación.

> **Implementación:** Incluye fragmentos de HTML/plantillas que se insertan en otros archivos de plantilla.

* **Shortcode**

> **Uso:** Utilízalo en CMS como WordPress para incluir funcionalidades dinámicas dentro del contenido.

> **Finalidad:** Facilita la inclusión de funciones complejas en contenido estático de manera simple.

> **Implementación:** Utiliza las etiquetas o códigos breves que el CMS procesa y reemplázalo con el contenido correspondiente.

***

### ¿Cómo creo e invoco mi primer Partial?

*  **Crea el archivo del Partial**

> Entra a la carpeta layouts/partials dentro de tu proyecto Hugo.

> Crea un archivo .html para tu Partial. Por ejemplo, header.html.

* **Escribir el código del Partial**

> Abrir header.html y escribe el HTML que deseas reutilizar.

*  **Invocar el Partial**

> Abrí la plantilla en la que deseas incluir el Partial. Por ejemplo, layouts/_default/baseof.html. Usa la función partial de Hugo para incluir el Partial.

***

### ¿Cómo creo e invoco mi primer Shortcode?

 * **Crea el archivo del Shortcode**

> Entra a la carpeta layouts/shortcodes dentro de tu proyecto Hugo. Crea un archivo .html para tu shortcode. Por ejemplo, myshortcode.html.

> Escribí el código del shortcode. Abrí myshortcode.html y escribí el HTML/Go Templating que deseas reutilizar.

* **Invocar el Shortcode**

> Usa el shortcode en un archivo de contenido. Abrí un archivo de contenido en content/, por ejemplo, content/posts/my-first-post.md.

> Invoca el shortcode usando la sintaxis de Hugo.