1. [Adding HTML entities in your stylesheets](#adding-html-entities-in-your-stylesheets)

### Adding HTML entities in your stylesheets
This may be useful, for example, to append the Celsius symbol to all elements having some specific class. Lets say you define a 'celsius' class, and add this to any element that needs to display the Celsius symbol. To achieve this, write your CSS class as follows:

```
.celsius {
  &:after {
    content: " \2103";
  }
}
```

The number 2103 is the hexadecimal value of the UTF code point for &#8451; and needs to be prefixed with a '\'. See [this](https://www.w3schools.com/charsets/ref_utf_letterlike.asp) w3schools page that lists several different characters you can express in this manner. Note that in HTML, you must prefix the code point with a '&#x' and suffix it with a ';'. 
