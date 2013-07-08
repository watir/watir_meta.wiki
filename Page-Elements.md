# Buttons

In web applications, we generally submit information we have entered or selected in the web page by clicking links, buttons and images, or by hitting Enter/Return on our keyboard.

Watir clicks buttons on a web page by looking at the attributes available in the _\<button\>_, _\<input type="button"\>_, _\<input type="image"\>_,  _\<input type="reset"\>_, and _\<input type="submit"\>_ HTML tags. Common attributes are _id_, _name_ and _value_.

## HTML Buttons

What you see in the web browser:

<input type="button" id="one" name="clickme" value="Click Me">

This is the tag in the HTML source:

    <input type="button" id="one" name="clickme" value="Click Me">

### _id_ Attribute

This is the Watir code you need to click a button using the _id_ attribute:

    ie.button(:id, "one").click

### _name_ Attribute

This is the Watir code you need to click a button using the _name_ attribute:

    ie.button(:name, "clickme").click

### _value_ Attribute

This is the Watir code you need to click a button using the _value_ attribute:

    ie.button(:value, "Click Me").click

## Image Buttons

_\<input type="image"\>_ tag looks like an image, but acts like a button. Like HTML buttons it can be accessed by _id_, _name_ and _value_ attributes. Image buttons can also be accessed by their _src_ attribute.

### _src_ Attribute

This is the tag in the HTML source:

    <input type="image" src="images/doit.gif">

This is the Watir code you need to click a button with an image using the _src_ attribute as a regular expression:

    ie.button(:src, /doit/).click

In this case we're looking for a button with _doit_ as part of the _src_ attribute.

# Checkboxes

Watir _sets_ or _clears_ checkboxes by looking at the attributes available in the _\<input type="checkbox"\>_ HTML tag. Common attributes are _id_ and _name_.
What you see in the web browser:

Check Me: <input type="checkbox" id="one" name="checkme">

This is the tag in the HTML source:

    Check Me: <input type="checkbox" id="one" name="checkme">

## _id_ Attribute

Watir code to _set_ a checkbox using the _id_ attribute:

    ie.checkbox(:id, "one").set

Watir code to _clear_ a checkbox using the _id_ attribute:

    ie.checkbox(:id, "one").clear

## _name_ Attribute

Watir code to _set_ a checkbox using the _name_ attribute:

    ie.checkbox(:name, "checkme").set

Watir code to _clear_ a checkbox using the _name_ attribute:

    ie.checkbox(:name, "checkme").clear

# Links

You can use Watir to click links in a variety of ways. Watir can click links by looking at the link text you see in the browser or by looking at the attributes available in the _\<a\>_ HTML tag. Common attributes are _id_, _name_ and _href_.

Here is an example using a link to the Pickaxe book by the Pragmatic Programmers:

What you see in the web browser:

<a href="http://pragmaticprogrammer.com/titles/ruby/" id="one" name="book">Pickaxe</a>

What you see in the HTML source:

    <a href="http://pragmaticprogrammer.com/titles/ruby/" id="one" name="book">Pickaxe</a>

## _id_ Attribute

Watir code to click a link using the _id_ attribute:

    ie.link(:id, "one").click

## _name_ Attribute

Watir code to click a link using the _name_ attribute:

    ie.link(:name, "book").click

## Text

Watir code to click a link using link's text:

    ie.link(:text, "Pickaxe").click

## _href_ Attribute

Watir code to click a link using the _href_ attribute:

    ie.link(:href, "http://pragmaticprogrammer.com/titles/ruby/").click

# Radio Buttons

Watir _sets_ or _clears_ radio list items by looking at the attributes available in the _\<input type="radio"\>_ HTML tag. Common attributes are _id_ and _name_.

What you see in the web browser:

Click Me: <input type="radio" name="clickme" id="one">

This is the tag in the HTML source:

    <input type="radio" name="clickme" id="one">

## _id_ Attribute

Watir code to _set_ a radio list item using the and _id_ attribute:

    ie.radio(:id, "one").set

Watir code to _clear_ a radio list item using the _id_ attribute:

    ie.radio(:id, "one").clear

## _name_ Attribute

Watir code to _set_ a radio list item using the _name_ attribute:

    ie.radio(:name, "clickme").set

Watir code to _clear_ a radio list item using the _name_ attribute:

    ie.radio(:name, "clickme").clear

# Selection Boxes

Watir _sets_ or _clears_ an item in a selection box (or dropdown box) by looking at the attributes available in the _\<select\>_ HTML tag. Common attributes are _id_ and _name_.

What you see in the web browser:

<select id="one" name="selectme">
  <option></option>
  <option>Web Testing</option>
  <option>in Ruby</option>
  <option>is fun</option>
</select>

This is the tag in the HTML source:

    <select id="one" name="selectme">
      <option></option>
      <option>Web Testing</option>
      <option>in Ruby</option>
      <option>is fun</option>
    </select>

## _id_ Attribute

Watir code to _set_ a select box item using the _id_ attribute:

    ie.select_list(:id, "one").set("is fun")

## _name_ Attribute

Watir code to _set_ a select box item using the _name_ attribute:

    ie.select_list(:name, "selectme").set("is fun")

## Selection Box Methods

Watir code to _clear_ a select box item using the _id_ attribute:

    ie.select_list(:id, "one").clearSelection

Watir code to get the contents of a select list:

    contents = ie.select_list(:id, "one").getAllContents

NOTE: contents will be an array. This no longer seems to work.

## Select Multiple

Some select lists can have multiple selections instead of just one.  If multiple items can be selected in select box, Watir can _set_ or _clear_ an item.

What you see in the web browser:

<select id="one" name="selectme" multiple="multiple">
      <option></option>
      <option>Web Testing</option>
      <option>in Ruby</option>
      <option>is fun</option>
    </select>

This is the tag in the HTML source:

    <select id="one" name="selectme" multiple="multiple">
      <option></option>
      <option>Web Testing</option>
      <option>in Ruby</option>
      <option>is fun</option>
    </select>

You can set individual options using successive _set_s and you can clear everything that is selected with the clearSelection method.  The following code would select every option in the select list and then clear everything.

    ie.select_list(:id, 'one').set('Web Testing')
    ie.select_list(:id, 'one').set('in Ruby')
    ie.select_list(:id, 'one').set('is fun')
    ie.select_list(:id, 'one').clearSelection

# Text Fields

Watir _sets_ or _clears_ a text field by looking at the attributes available in the _\<input type="text"\>_ HTML tag. Common attributes are _id_ and _name_.

What you see in the web browser:

<input type="text" id="one" name="typeinme">

This is the tag in the HTML source:

    <input type="text" id="one" name="typeinme">

Note: There is also a file upload element that looks exactly like a text_field with a "Browse" button to the right.

## _id_ Attribute

Watir code to _set_ the text field with the string _Watir World_ using the _id_ attribute:

    ie.text_field(:id, "one").set("Watir World")

Watir code to _clear_ a text field using the _id_ attribute:

    ie.text_field(:id, "one").clear

## _name_ Attribute

Watir code to _set_ the text field with the string _Watir World_ using the _name_ attribute:

    ie.text_field(:name, "typeinme").set("Watir World")

Watir code to _clear_ a text field using the _name_ attribute:

    ie.text_field(:name, "typeinme").clear

# Forms

Forms aren't visible through the browser, but are used a lot in web applications. To find them, look at the HTML source for _\<form\>_ tag. Watir can submit forms in a variety of ways.

## Forms With Buttons

Watir can _submit_ buttons on a web page contained in a form by looking at the attributes available in the _\<input type="submit"\>_ HTML tag. Common attributes are _id_, _name_ and _value_.

This is the tag in the HTML source:

    <form>
      <input type=<span class="code-quote">"submit" id="one" value="Submit" /></span>
    </form>

### _id_ Attribute

This is the Watir code you need to click a button that will submit a form using the _id_ attribute:

    ie.button(:id, "one").click

## Forms With No Buttons

There may be input fields on a web page, but no button to submit. Instead, they will allow you to hit Enter/Return on your keyboard. When there is no button to submit the data, we can just submit the form itself.

Watir can _submit_ a form by looking at the attributes available in the _\<form\>_ HTML tag. Common attributes are _id_, _name_, _action_ and _method_.

This is the tag in the HTML source:

    <form  id="one" name="loginform" action="login" method="get">
      <input />
    </form>

### _id_ Attribute

Watir code to submit the form using the _id_ attribute:

    ie.form(:id, "one").submit

### _name_ Attribute

Watir code to submit the form using the _name_ attribute:

    ie.form(:name, "loginform").submit

### _action_ Attribute

Watir code to submit the form using the _action_ attribute:

    ie.form(:action, "login").submit

### _method_ Attribute

Watir code to submit the form using the _method_ attribute:

    ie.form(:method, "get").submit

# Frames

See [[Frames]].