# Embedded JavaScript
Embedded JS is a way of creating views and templates that can be embedded with JavaScript and data passed down from your JS apps.

## EJS Partials
Partials are sections of views that are typically repeated throughout the application, such as headers, footers, navigation sections. They can be rendered within other pages using special include tags in the HTML. 

If you had a view named header, in the directory `/views/partials/header.ejs`, you could insert it with one line into a the header tags of an HTML view:
```
<header>
   <% include ../partials/header %>
</header>
```
## Variables
Data from be passed down from your javascript application to the views through special tags.
If you had a string your app.js file called 'title' that held the string 'Embedding JS' you could pass it down to your view like so:

`<h1><%= title %></h1>`

This would render the view with the words, "Embedding JS". 

## Conclusion
EJS is similar to handlebars, the template system we've used before, but seems to be more powerful. 


