# Developing Test Cases

The goal of this user guide is to help you get started writing test cases quickly. Each section describes the methods for driving a web application. Select the ones you need for each page of your web application based on the content of each page in the application.

Plan what you need to get Watir to do before you begin scripting. Open your web browser with the application under test in front of you, and pay close attention to the objects on that page. What text fields require entries? What buttons need to be pushed? What links need to be clicked on? It sometimes helps to write out the steps it will take to exercise a test first, and then filling in the Watir scripting code to satisfy each of those steps.

To start developing a test:

* Open your text editor.
* Name your test file with a _.rb_ (Ruby) extension (like _test.rb_).
* Provide your new test file with access to the Watir tool by entering this statement at the beginning of your test script: `require 'watir'`
* Open Internet Explorer and navigate to the application you wish to test.
* Interact with it to design your test case.
* Type the corresponding Watir methods into your test script.
* Verify the results.

# Example Test Case

## Google Test Search

This document walks through a very simple Google Search test case:

````
#-------------------------------------------------------------#
# Demo test for the Watir controller.
#
# Purpose: to demonstrate the following Watir functionality:
#   * entering text into a text field,
#   * clicking a button,
#   * checking to see if a page contains text.
# Test will search Google for the "pickaxe" Ruby book.
#-------------------------------------------------------------#

# the Watir controller
require "watir"

# set a variable
test_site = "http://www.google.com"

# open a browser
browser = Watir::Browser.new

# print some comments
puts "Beginning of test: Google search."

puts " Step 1: go to the test site: " + test_site
browser.goto test_site

puts " Step 2: enter 'pickaxe' in the search text field."
browser.text_field(:name, "q").set "pickaxe" # "q" is the name of the search field

puts " Step 3: click the 'Google Search' button."
browser.button(:name, "btnG").click # "btnG" is the name of the Search button

puts " Expected Result:"
puts "  A Google page with results should be shown. 'Programming Ruby' should be high on the list."

puts " Actual Result:"
if browser.text.include? "Programming Ruby"  
  puts "  Test Passed. Found the test string: 'Programming Ruby'. Actual Results match Expected Results."
else
  puts "  Test Failed! Could not find: 'Programming Ruby'." 
end

puts "End of test: Google search."
````

To begin, copy the above code into a file named _google_search.rb_ and open it in a text editor. To open it with SciTE, simply right-click the file in Windows Explorer, and select _Edit_ from the popup menu.

The format of this example will be to show the Ruby test case scripting code in a box as you would see it in a text editor, with an explanation after it.

## Getting Started

Open Internet Explorer, and try out the test case manually on your own:

* go to the [Google](http://www.google.com) home page
* enter _pickaxe_ in the search text field
* click the _Google Search_ button

### Expected Result

A Google page with results should be shown. _Programming Ruby_ should be high on the list.

Once you have tried the test case out manually, it's time to automate the test case using Watir. Return to the [Google](http://www.google.com) home page and view the page source: _right mouse click > View Source_. Now you can follow along and see how to automate this test with Watir based on the HTML tags in the Google search web application.

## Section 1: Comments

Test cases should be commented, just as program code should be commented. In Ruby, any text on a single line that follows a _#_ is a comment, and is ignored by the Ruby interpreter at run time.

What you see in the text editor:

    #-------------------------------------------------------------#
    # Demo test for the Watir controller.
    #
    # Simple Google test written by Jonathan Kohl 10/10/04.
    # Purpose: to demonstrate the following Watir functionality:
    #   * entering text into a text field,
    #   * clicking a button,
    #   * checking to see if a page contains text.
    # Test will search Google for the "pickaxe" Ruby book.
    #-------------------------------------------------------------#

Styles differ with comments, but they can really help with test case maintenance. In this case, the author has provided their name, a date and a purpose of the test case. This is here to improve readability, and to help others who may be using the test to understand what it does.

## Section 2: Includes

To use Watir, or any other library in our test case, requires us to tell the program where to find the library.

What you see in the text editor:

    # the Watir controller
    require "watir"

When we run our test script, the Watir library is loaded so that our test cases can use it.

## Section 3: Declare Variables

If we are going to use something in our script more than once, or something that could change, we can declare it as a variable and reuse it throughout the script. Some objects we can use for testing tend to change, such as URLs for applications we are testing. In this script, we assign the test URL as a variable. If it changes, we only have to change it in one place.

What you see in the text editor:

    # set a variable
    test_site = "http://www.google.com"

The test case author has chosen to assign the URL to a variable called _test_site_. It may not be much of an issue in this test case, but using variables for test URLs is often a good practice.

## Section 4: Open an Internet Explorer Browser

To begin driving Internet Explorer, we need to tell Watir to open an instance for testing.

What you see in the text editor:

    # open the IE browser
    ie = Watir::IE.new

To explain what this is doing, we can start from the right of the _=_ operator. We send a message _new_ to the _IE_ (Internet Explorer) class that is inside _Watir_ module, and assign it to a variable called _ie_. The _ie_ variable is a local variable (like _test_site_). This means it can be accessed from our script, but not from other Ruby functions or methods.

## Section 5: Interacting With Google

Now we are ready to start automating the steps we ran manually using Watir.

### Beginning the test case

What you see in the text editor:

    # print some comments
    puts "Beginning of test: Google search."

_puts_ is a reserved word in the Ruby language that tells the Ruby Interpreter to print whatever comes after it contained in quotes to the screen. We could just as easily write this information to a file. These _puts_ statements are in this test case to make it more self-explanatory. You can print to the screen as a "friendly message" (e.g. telling the user something is loading while they are waiting for results, or printing a result as "The answer is 5" instead of just "5") or as "flagging" and that is to print to the screen for debugging purposes. Printing what we are doing when we automate the test case is useful for debugging when developing test cases, and for quickly repeating failures for bug reports when the test case doesn't pass.

### Step 1: Go to the Google site

This test case follows a pattern of printing out what we intend Watir to do on a web application, followed by the Watir scripting code to carry out that action. This is a style of test case development that is useful for tracking down test case failures quickly.

What you see in the text editor:

    puts " Step 1: go to the test site: " + test_site
    ie.goto test_site

The first line uses a _puts_ statement to print out the test case step we are attempting to the screen. The second line uses the Watir method _goto_ to direct the test case to the test site: [http://www.google.com](http://www.google.com) (stored in the variable _test_site_). When we print out the variable, we concatenate it to the string (the part in quotes) by using the _+_ sign.

### Step 2: Enter Search Term _pickaxe_ in the search field

We need to enter the term to search in the text field on the Google home page.

What you see in the text editor:

    puts " Step 2: enter 'pickaxe' in the search text field."
    ie.text_field(:name, "q").set "pickaxe" # "q" is the name of the search field

The first line prints the step we are on to the screen. The second line enters the text _pickaxe_ in the text field named _q_. The comment telling the user that _q_ is the name of the text field is optional.

This is the tag in the HTML source with the _name_ attribute we used:

    <input maxlength=2048 name=q size=55 title=<span class="code-quote">"Google Search" value=""></span>

The text field has a name attribute _q_, so we use that to tell Watir what object to interact with.

### Step 3: Click the _Google Search_ button

We need to click the search button to activate the Google Search functionality.

What you see in the text editor:

    puts " Step 3: click the 'Google Search' button."
    ie.button(:name, "btnG").click # "btnG" is the name of the Search button

The first line prints the step we are on to the screen. The second line clicks the _Google Search_ button.

This is the tag in the HTML source with the _name_ attribute we used:

    <input name=btnG type=submit value=<span class="code-quote">"Google Search"></span>

## Section 6: Evaluating the Results

### The Expected Result

This test case prints out what the Expected Result should be prior to the test case using Watir to evaluate the results.

What you see in the text editor:

    puts " Expected Result:"
    puts "  A Google page with results should be shown. 'Programming Ruby' should be high on the list."

These two statements simply print the expected result of the test to the screen.

### Verify Results

Using Watir and a little Ruby, we can evaluate the results to verify whether the test case passed or failed.

    puts " Actual Result:"
    if ie.text.include? "Programming Ruby"
      puts "  Test Passed. Found the test string: 'Programming Ruby'. Actual Results match Expected Results."
    else
      puts "  Test Failed! Could not find: 'Programming Ruby'."
    end

There is a lot more in this section, but we can break it down.

* The first line prints out the _Actual Result_ heading to the screen.
* The second line gets the text of the page and then calls the _include?_ method to determine whether _Programming Ruby_ appears on the first page.
* Using an if statement, we evaluate whether the _include?_ method was _true_ or _false_.
    * If _include?_ returns _true_ (or actually anything but _false_), the text _Programming Ruby_ appears. The test case passes and we print the _Test Passed._ message.
    * Else, if _include?_ returns _false_, the text _Programming Ruby_ does not appear. The test case fails and we print the _Test Failed!_ message.
* We close the conditional _if_ section with an _end_ statement.

### End of Test Case

What you see in the text editor:

    puts "End of test: Google search."

Prints message to the user that the test case has ended.