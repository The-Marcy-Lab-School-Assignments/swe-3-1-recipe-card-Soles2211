Short Response Questions swe-3-1
================================

Answer the following questions in your own words. Each response should be 2-4 sentences.

Question 1: HTML Structure
--------------------------

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**

The `<head>` and `<body>` tags are both structural elements of every HTML page. The `<head>` holds metadata, which is information about the site that wont show up on the page. The `<body>` contains the visible content of the page.

Question 2: Semantic HTML
-------------------------

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**

**We should use semantic elements like** `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything because semantic elements describe their purpose, making our page more organized. They also increase accessibility for those with disabilities (for example, people who use screen-readers).

Question 3: CSS Selectors
-------------------------

Given the following HTML:

    <ul>
      <li class="vegetable">Carrots</li>
      <li class="vegetable">Broccoli</li>
      <li class="fruit" id="favorite">Mango</li>
    </ul>

Write THREE different CSS rules:

1.  One that makes ALL list items have a `yellow` background
    
2.  One that makes only the vegetables have `green` text color
    
3.  One that makes only the Mango `bold`
    

**Your Answer:**

    li {
      background-color: yellow;
    }
    
    .vegetable {
      color: green;
    }
    
    #favorite {
      font-style: bold;
    }
 

Question 4: The Box Model
-------------------------

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**

The CSS box model is the way HTML elements are represented in the browser. The content is the space that an element takes up, while the padding is the space around that element. The border surrounds the padding, and the margin is the spacing between elements.

Question 5: Box-Sizing
----------------------

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**

`box-sizing: border-box` solves the problem of confusing layout calculations caused by padding and border being added on top of the width and height. With `border-box`, the width includes the content, padding, and border. We include it in a CSS reset so it makes layouts predictable no matter which browser you use.

Question 6: Display Property
----------------------------

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**

The difference between `display: block`, `display: inline`, and `display: inline-block` is that `block` stacks elements vertically, `inline` displays them horizontally within a line of text, and `inline-block` displays them horizontally, with control over height and width. You might use `inline-block` if you want to make an element (like a list item) on the same line, but want to have control over their size.