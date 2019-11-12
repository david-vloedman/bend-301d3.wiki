# Components
Components, which appears to be partials, are reusable portions of views; such as headers, footers, navigation or any part of a view that exists in more than on view.

Partials are defined in standalone EJS files, within these exists the HTML making up the component of the view you need repeated.

After creating the EJS partial that describes the component you can reference it in any other view you need it.

If you had a partial called 'footer.ejs' that exists within a folder called 'partials, referring to it in another view would look like so:

`<%- include('partials/footer') -%>`

