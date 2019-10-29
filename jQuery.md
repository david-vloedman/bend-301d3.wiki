# jQuery

***
## What is jQuery?

***
jQuery is a JavaScript file you can incorporate into your web pages to make manipulating the DOM a simpler task. It saves the user from having to ensure all their code is backwards compatible with browsers, this alone is a great benefit to using jQuery. It also makes event handling and DOM selection a much smoother process.

## Using the jQuery() function 
A function named jQuery() allows you to pass it a CSS style selector. The function will retrieve the element and return it as an object you can manipulate through JavaScript.

### An Example

`$('body').attr('color', '#0000ff');`

The snippet above selects the body of the page and changes the color attribute to blue through the function attr().

`$('#title').hide();`

This snippet shows how an element can be selected by id in the same way you would in CSS. 

`$('h1.headings').empty();`

And the last snippet shows that classes, just like ID's can be accessed through CSS-style selectors. In this case, we are selecting all the h1 elements of the class 'headings.'

## Conclusion

***
This is just a small example of jQuery's selectors. jQuery provides a plethora of methods that can manipulate a DOM selection as well as handle events and create common animation of elements with a single function call!