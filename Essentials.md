> TLDR:
> * `<!DOCTYPE>`
> * `<html>`
> * `<head>`
> * `<title>`
> * `<body>`

## `<!DOCTYPE>`
___
Defines the type of the document to be rendered by the browser and is **required** on every HTML page.

> Note: The `<!DOCTYPE>` is *not* a **tag**. It is a **declaration** providing information to the browser.

In the past (think early Internet Explorer & Netscape), a document needed to be very specificly declared depending on what types of elements and stylistic tags were needed to render the page.
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/transitional.dtd">
```
However, as web standards have been agreed upon and best practices have pulled web styling out of the markup deprecating old technologies

However, as web standards and best practices have been agreed upon, a simpler future proof declaration was created:
```
<!DOCTYPE html>
```
Quite a bit easier to remember, right?
#### Do This:
* If you don't already have an **index.html** page, create one now.
* On line 1, write out your doctype declaration
```
<!DOCTYPE html>
```

## `<html>`
___
The outermost root element of your page.

This tag is like your skin. It holds everything together and keeps you from making a huge mess. Every page will have begin with an open `<html>` tag right after the `<!DOCTYPE>`. The very last element will always be the closing `</html>` tag.
#### Do This:
* Right after your doctype, create an open `<html>` tag.
* Enter down a few lines and create the closing `</html>` tag.
```
<!DOCTYPE html>
<html>


</html>
```

## `<head>`
___
The element that contains all meta information about the document.

Just like you, your also have a head. A website does also. And just like your head, the website has thoughts. These thoughts (or meta info) is stuff a website needs that (mostly) the user doesn't need to see.
#### Do This:
* Inside of the `<html>` tags, create an open and closing `<head>` tag.
```
<!DOCTYPE html>
<html>
  <head>
  
  </head>

</html>
```

> Note: Please notice the indention of the `<head>` open and closing tag. Whenever an element is nested inside another, you indent it. Make it a habit.

Inside of the `<head>` tag, you'll declare character sets, viewport settings, page titles, and link up to external stylesheets.

For now, you only need to worry about one tag: The title tag.

## `<title>`
___
This tag is ***required*** in every HTML page and it defines the title of the document.

What you write between the open and closing tag show up in the tab of the browser window and is super important for SEO ranking.

![title_info.jpg](resources/D34ABA9C9B0644785436568F8E422E09.jpg =1775x951)

#### Do This:
* Inside of the `<head>` tags, create an open and closing `<title>` tag. Between those tags, write a relavent project title.
```
<!DOCTYPE html>
<html>
  <head>
    <title>Websites for Beginners</title>
  </head>

</html>
```

## `<body>`
___
The element that contains all meta information about the document.

Just like you have a head, you also have a body. Well, so does a website. And just like your body, this is where all the guts of your website will go.

That's pretty much all there is to this tag. If you want the user to see something, make sure it's inside this element.
#### Do This:
* **After** the closing `</head>` tag, create an open `<body>` tag.
* Enter down a few lines and create the corresonding closing `</body>` tag.
```
<!DOCTYPE html>
<html>
  <head>
    <title>Websites for Beginners</title>
  </head>
  <body>
  
  </body>
</html>
```

That's it.

Let's build a website.