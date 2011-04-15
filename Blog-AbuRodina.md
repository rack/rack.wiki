To create links to other wiki pages, simply wrap the page's name in [[ (square brackets.) For example, [[Blog AbuRodina]] will link to the wiki page titled “Blog AbuRodina”.

You can also use this syntax to make quick external links; for example, [[http://www.facebook.com/pages/Abu-Rodina/108689289176991?sk=wall]] will make a link http://www.facebook.com/pages/Abu-Rodina/108689289176991?sk=wall.

To link to files that exist in your wiki's git repository, use the file link tag.

[[AbuRodina|aburodina.pdf]]

… appears as AbuRodina and link to aburodina.pdf in your wiki's git repository.

To link to images that exist in your wiki's git repository, you should use the image tag. For example [[aburodina.png]] will display the image aburodina.png directly on your page.

To place the image in a frame, use the frame option. Adding alt text will display it as a caption underneath the image:

[[aburodina.png|frame|alt=aburodina and his precious wiki]]

You can also specify a max width or max height for your images by passing the width or height options. These must be specified in either px or em units. For example:

[[aburodina.png|width=500px]]

You can get automatic syntax highlighting of many languages in the wiki. The syntax for syntax-highlighted code blocks is as follows:

```ruby
def foo
  puts 'bar'
end
```

This block will appear as syntax-highlighted Ruby. Note the ruby prefix directly after the first set of ``` (backticks); this is necessary to specify the language. Many languages are supported; for a full list, see the list of lexers.

GitHub wikis use MathJax to nicely typeset mathematical equations written in TeX. Inline equations are delimited by \( and \). If you want your equation to appear on a separate line, you can use block-style delimiters, which are \[ and \]. For example, the Pythagorean theorem in this syntax is \[a^2 + b^2 = c^2\].