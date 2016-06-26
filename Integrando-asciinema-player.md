
* https://asciinema.org
* https://github.com/asciinema/asciinema-player
* https://github.com/rajgoel/reveal.js-plugins/issues/11

Required:
 * Download asciinema-player.js and asciinema-player.css from https://github.com/asciinema/asciinema-player to plugin/asciinema directory.
 * Use `asciinema rec <filename>.json` to create your asciicast file.
 * Include in your slide a `<div class="asciicast">` containing a JSON reference to your file with an "URL" tag, inside a comment.


```
    <head>
        ...
        <link rel="stylesheet" type="text/css" href="plugin/asciinema/asciinema-player.css" />
       ....
```
```
    <section>
       <h2>Using the ping command</h2>
        <div class="asciicast">
           <!--
           {
             "URL": "ping.json"
           } 
           -->
       </div>
    </section>
```
```
    Reveal.initialize({
        ...
        anything: [ 
            ...
                  {className: "asciicast",
                           defaults: { theme: 'monokai', fontSize: '15px' },
                           initialize: (function(container, options) {
                                     asciinema.player.js.CreatePlayer(container, options.URL, options);
                            })
                   },
            ...
        dependencies: [
            ...
            { src: 'plugin/asciinema/asciinema-player.js' },
            { src: 'plugin/anything/anything.js' },
           ```

```
