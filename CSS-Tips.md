1. [Adding HTML entities in your stylesheets](#adding-html-entities-in-your-stylesheets)

### Adding HTML entities in your stylesheets
I use this to add non-ASCII symbols, for example, the Celsius symbol, to all elements having some specific class. Let's say you define a 'celsius' class and you add this to any element that needs to display the Celsius symbol. The relevant CSS would look like this:

```
.celsius {
  &:after {
    content: " \2103";
  }
}
```

First off, I must note that I'm using [Sass](http://sass-lang.com/) to simplify coding my stylesheets - I'm utilizing a nested style here as well as '&', which resolves to the parent selector which in this case is '.celsius' (see this [Sass article](http://sass-lang.com/documentation/file.SASS_REFERENCE.html#Referencing_Parent_Selectors_____parent-selector)) for more details on the latter). Neither of these two features is part of the CSS specification.  Sass is CSS extension that preprocesses its input and outputs a valid CSS file. 

The '2103' here is the hexadecimal value of the UTF code point for &#8451;, and needs to be prefixed with a '\\'. See this [w3schools page](https://www.w3schools.com/charsets/ref_utf_letterlike.asp) that lists several different characters you can express in this manner. Note that if you wanted to code the symbol directly in HTML, you must prefix the code point with a '&#x' and suffix it with a semicolon, i.e. '\&#x2103;'. 
