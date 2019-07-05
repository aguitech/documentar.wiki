# Idea principal

En esta Wiki colocaremos nuestros puntos de vista sobre la **Usabilidad**, **Diseño**, **Funcionalidad** que podemos mejorar de cada módulo.

## Módulos

- [Login](https://github.com/aguitech/documentar/wikis/Login)
- [Tablero](https://github.com/aguitech/documentar/wikis/Tablero)
- [Reportes Contables](https://github.com/aguitech/documentar/wikis/ReportesContables)

## Créditos 

* [Hector Aguilar](https://gitlab.com/aguitech) :soccer:
* [Hector Aguilar](https://github.com/aguitech) :soccer:



Fuente
https://gitlab.com/help/user/markdown


>>>
No todo lo que es oro brilla,
remedio chino e infalible

>>>



>>>
If you paste a message from somewhere else

that spans multiple lines,

you can quote that without having to manually prepend `>` to every line!
>>>


```
def function():
    #indenting works just fine in the fenced code block
    s = "Python code"
    print s
```


~~~
Tildes are OK too.
~~~



# H1
## H2
### H3
#### H4
##### H5
###### H6

Alternatively, for H1 and H2, an underline-ish style:

Alt-H1
======

Alt-H2
------



Inline-style (hover to see title text):

![alt text](img/markdown_logo.png "Title Text")

Reference-style (hover to see title text):

![alt text1][logo]

[logo]: img/markdown_logo.png "Title Text"




Here's a sample video:

![Sample Video](img/markdown_video.mp4)




<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. HTML <em>tags</em> will <b>always</b> work.</dd>
</dl>









<dl>
  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. HTML tags will always work.</dd>

  <dt>Markdown in HTML</dt>
  <dd>

  Does *not* work **very** well. HTML tags will always work.

  </dd>
</dl>





| header 1 | header 2 | header 3 |
| ---      |  ------  |----------|
| cell 1   | cell 2   | cell 3   |
| cell 4 | cell 5 is longer | cell 6 is much longer than the others, but that's ok. It will eventually wrap the text when the cell is too large for the display size. |
| cell 7   |          | cell <br> 9 |







| Left Aligned | Centered | Right Aligned | Left Aligned | Centered | Right Aligned |
| :---         | :---:    | ---:          | :----------- | :------: | ------------: |
| Cell 1       | Cell 2   | Cell 3        | Cell 4       | Cell 5   | Cell 6        |
| Cell 7       | Cell 8   | Cell 9        | Cell 10      | Cell 11  | Cell 12       |








```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

```python
def function():
    #indenting works just fine in the fenced code block
    s = "Python syntax highlighting"
    print s
```

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

```
No language indicated, so no syntax highlighting.
s = "There is no highlighting for this."
But let's throw in a <b>tag</b>.
```
