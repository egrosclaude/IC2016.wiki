
## TODOs
- Minimizar el preview de MathJax
- Makefile
- https://github.com/matbury/mod_revealjs
- http://deanm.github.com/pre3d
- https://a.bun.ch/of/slides/ipv6-basics
- git submodule add https://github.com/hakimel/reveal.js revealjs

## About SMIL SVG animations being deprecated
- https://www.reddit.com/r/angularjs/comments/3lguuo

## Un problema que me tuvo en jaque

1. Estoy haciendo material para las clases usando reveal.js (https://github.com/hakimel/reveal.js), un framework para hacer presentaciones HTML.

2. El framework tiene varios plugins opcionales, entre ellos uno para insertar en el HTML código LaTex, y generar SVGs de las fórmulas, al momento de presentación de la página, usando MathJax (http://mathjax.readthedocs.org/en/latest/index.html). MathJax se puede descargar y usar en forma local o el navegador puede conectarse a su red de distribución https://cdn.mathjax.org/mathjax/latest/MathJax.js a demanda de la página.

3. Durante las clases no tengo acceso a Internet, por lo cual descargué y configuré el plugin de MathJax para usar en forma local con mi máquina. Sin embargo, las mismas páginas las publico en PEDCO, y quiero que los alumnos usen el repositorio CDN de MathJax. Tocando el switch de configuración del plugin puedo hacer que la página use uno u otro método.

4. Hasta ahora me manejé con dos versiones de las cosas, esto por ahora no es el problema aunque un día me gustaría resolverlo (que si la página está siendo visualizada en MI máquina se use la versión local, y si no, no; y que haya una única versión de la página y yo no tenga que controlar cuál subo al PEDCO).

5. Hasta aquí todo bien. Aparece el problema cuando incorporo un toolkit llamado Tangle (http://worrydream.com/Tangle) que resuelve la creación de contenido reactivo. La idea es pasar de hacer transparencias a algo más tipo courseware, con ejercicios interactivos, modelizaciones de cosas, etc. Tangle también utiliza MathJax, o sea, no obligatoriamente, pero quiero decir que no son incompatibles ni nada.

6. Para usar Tangle se construye una función Javascript que cuelga un objeto Tangle de un elemento del DOM, donde el usuario define unas variables con unas ciertas propiedades, que las hacen legibles y escribibles desde funciones que pertenecen a ese objeto Tangle. Este objeto tiene un método initialize() y uno update() para cuando las variables cambian de estado. 

7. La forma de ser activado aconsejada por Tangle es insertar una llamada al factory de ese objeto Tangle como body onload. Intenté en su lugar colgar la activación de la inicialización de Reveal, que a su vez inicializa sus propios plugins, porque me parecía más ordenado, pero no le emboqué ni cerca así que les hice caso. Logré hacer un objeto Tangle que hace lo que yo quiero y usa MathJax. Está visible acá: https://rawgit.com/egrosclaude/IC2016/master/Representaci%C3%B3n%20Digital%20de%20Datos.html#/62. Si todo anda bien, poniendo un número cualquiera tiene que aparecer una formulita LaTeX linda abajo.

8. Ahora mi problema es como sigue: si uso la página almacenada localmente en mi máquina y no estoy conectado a Internet, por más que tenga especificada la configuración "local" de MathJax, al menos según lo configura Reveal, esa diapositiva no anda. No hace nada porque falla el script. Si la página se carga teniendo conexión a Internet y después se corta, el objeto sigue funcionando un rato pero menos de una hora (cargué la página, comprobé que andaba, suspendí la máquina, me fui a clase donde no tenía conexión, y una hora después cuando la quise usar no anduvo). Si recargo la página sin conexión a Internet el objeto deja de funcionar.

9. Mi script llama, en la inicialización, a un objeto MathJax.Hub para generar el SVG al vuelo. Comentando las llamadas a MathJax en mi script el script anda, aunque, claro, sin generar la formulita. La consola de developer de mi Chrome da un par de errores, uno dice exactamente el error que le da a este tipo: https://groups.google.com/forum/#!msg/mathjax-users/CQdQewf5tqg/bEVKUrL8BgAJ pero en ese foro le contestan que no es problema. Hay otro, que es aparentemente relacionado con Awesome Font, que es usada por otro plugin, pero no parece ser el problema. El error que aparece y desaparece al comentar/descomentar las llamadas es "Can't make callback from given data" (pantalla adjunta).  

10. Me da la impresión de que el problema es que, al cargarse en el onload del body, el script intenta pedirle algo al MathJax que todavía no ha sido inicializado por Reveal. En la función de inicialización pide la lista de campos de tipo math.

11. SOLUCIONADO - Desplacé la obtención de lista de campos a la función update. Con esto le doy tiempo al Reveal para inicializar su plugin. Ahora anda off line.

