Use this section as a quick reference to common Watir tasks.

## Getting Started

Load the Watir library
```ruby
   require 'watir'
```
Open a browser
```ruby
   browser = Watir::Browser.new
```

Open Browser at the specified URL
```ruby
   browser = Watir::Browser.start("http://google.com")
```

Go to a specified URL
```ruby
   browser.goto("http://amazon.com")
```

Close the browser
```ruby
   browser.close
```

## Accessing an Element

Text box or text area
```ruby
   t = browser.text_field(:name, "username")
```

Button
```ruby
   b = browser.button(:value, "Click Here")
```

Drop down list
```ruby
   d = browser.select_list(:name, "month")
```

Check box
```ruby
   c = browser.checkbox(:name, "enabled")
```

Radio button
```ruby
   r = browser.radio(:name, "payment type")
```

Form
```ruby
   f = browser.form(:name, "address")
   f = browser.form(:action, "submit")
```

Link
```ruby
   l = browser.link(:url, "http://google.com")
   l = browser.link(:href, "http://google.com")
```

Table cell in a table (2nd row, 1st column)
```ruby
   td = browser.table(:name, 'recent_records')[2][1]
```

## Check the Contents

Return the html of the page or any element
```ruby
   browser.html
   e.html
```

Return the text of the page or any element
```ruby
   browser.text
   e.text
```

Return the title of the document
```ruby
   browser.title
```

Get text from status bar
```ruby
   browser.status
   => "Done"
```

Return true if the specified text appears on the page
```ruby
   browser.text.include? 'llama'
```

Return the contents of a table as an array
```ruby
   browser.table(:id, 'recent_records').to_a
```


## Manipulate the Element

Click a button or link
```ruby
   b.click
   l.click
```

Enter text in a text box
```ruby
   t.set("mickey mouse")
```

Enter multiple lines in a multi-line text box
```ruby
   t.set("line 1\nline2")
```

Set radio button or check box
```ruby
   c.set
   r.set
```

Clear an element
```ruby
   t.clear
   c.clear
    r.clear
```

Select an option in a drop down list
```ruby
   d.select "cash"
   d.set "cash"
```

Clear a drop down list
```ruby
   d.clearSelection
```

Submit a form
```ruby
   f.submit
```

Flash any element (useful from the watir-console)
```ruby
   e.flash
```

##Browser options

These can only be used with the watir-classic gem (watir version < 4.0) on Internet Explorer.

Speed up execution
(or use the "-b" command line switch)
```ruby
   browser.speed = :fast
```

Maximize browser window
```ruby
   browser.maximize
```

Pop browser window to front
```ruby
   browser.bring_to_front
```
