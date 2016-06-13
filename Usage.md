# Usage
## Pre-requisits
### jQuery and jQuery-UI
Include jQuery and jQuery-UI libraries to your page, jQuery-UI css is not required.
```html
<script src="//code.jquery.com/jquery-2.2.4.min.js"></script>
<script src="//code.jquery.com/ui/1.11.4/jquery-ui.min.js"></script>
```
### Bootstrap 3
This version of Tokenize use the bootstrap 3.
```html
<link href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css" rel="stylesheet" />
<script src="//maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
```
### Tokenize2
Include the current version of Tokenize2 to your page.
```html
<link href="tokenize2.css" rel="stylesheet" />
<script src="tokenize2.js"></script>
```
## How to use
Tokenize2 works only with select control, so firstable you have to create a new select control.
```html
<select id="tokenize" multiple>
    <option value="FR">France</option>
    <option value="IT">Italy</option>
    <option value="DE">Germany</option>
    <option value="CH">Switzerland</option>
</select>
```
**Warning: Don't forget the attribute "multiple" on the select**

Next just call the Tokenize2 plugin with javascript.

```js
$('#tokenize').tokenize2();
```