# Update / Delete
Understanding what happens to data in a form when it is submit.


## Form action attribute
The HTML `<form>` element as an attribute called "action" that describes where the data in the input fields at the time of submit is sent.

## Form method attribute 
The HTML `<form>` element has an attribute called "method" and describes how the data in the input fields is sent to where the action attribute describes.

One action is GET. This is the standard way browsers request data from servers. They request the data they need through a URL that specifies their request. When a form submits data through GET, the values in the form are appended to the URL specified by the action attribute of the same form. The server can then parse out this data.

The other action is POST. When the data in the form is sent via the post method, it is not appended to the URL. The data is instead, within the body of it's request to the server.

