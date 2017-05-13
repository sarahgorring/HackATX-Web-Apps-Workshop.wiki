## HTML
### What is HTML?
* HTML stands for hypertext markup language
* it is used to give structure to the content of your web page
### Tags
* HTML elements are the building blocks of HTML pages, elements are represented by tags
* The \<!DOCTYPE html> declaration defines this document to be HTML5
* The \<html> element is the root element of an HTML page
* The \<head> element contains meta information about the document
* The \<title> element specifies a title for the document
* The \<body> element contains the visible page content
* The \<h1> element defines a large heading
* The \<p> element defines a paragraph
* HTML's nested structure looks something like this ![](https://github.com/sarahgorring/HackATX-Web-Apps-Workshop/blob/master/images/Screen%20Shot%202017-05-13%20at%209.05.48%20AM.png)
### Attributes
* All HTML elements can have attributes
* Attributes provide additional information about an element
* Attributes are always specified in the start tag
* Attributes usually come in name/value pairs like: name="value"
    
    \<a href="https://www.w3schools.com">This is a link\</a>
    
    \<img src="w3schools.jpg" width="104" height="142">

## CSS
### Why do we need CSS?
* CSS stands for Cascading Style Sheet
* CSS is a language that describes the style of an HTML document and elements should be displayed
* If we didn't use CSS, the best we could make websites look is [this](https://www.warnerbros.com/archive/spacejam/movie/jam.htm)
### Creating a Stylesheet
* You can add styling directly to your HTML document, this is typically bad practice because it's jumbled looking, and you can't reuse it
* To create a new stylesheet create a new file in your favorite text editor and save it as  <filename>.css file
* To link this stylesheet to your HTML, add:

      <link rel="stylesheet" href="<filename>.css">
*
* To add styling to an element you use the name of the element, for example:

       p {
         color: #000;
       }
* To add styling to a class use .<class name>, ex:

       .container {
         background-color: blue;
       }

* To add styling to and element id use #<id name>, ex:

      #personal-picture {
        max-height: 200px;
      }

