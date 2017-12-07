### Adding HTML entities in your stylesheets
This may be useful, for example, to append the Celsius symbol to all elements having some specific class. Lets say you define a 'celsius' class, and add this to any element that needs to display the Celsius symbol. To achieve this, write your CSS class as follows:

```
.celsius {
  &:after {
    content: " \2103";
  }
}
```

The number 2103 is the hexadecimal value of the UTF code point for &#2103;.
