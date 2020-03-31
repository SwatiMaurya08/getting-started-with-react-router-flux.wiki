# React Core Concepts

## Intro
Now that our [development environment](https://github.com/SwatiMaurya08/getting-started-with-react-router-flux/wiki/Environment-Setup) is set up, let's learn some key React features so that we can put it to use. In this page, we'll begin by comparing **React's model** to the **MVC pattern**. Then we'll explore one of the most unique aspects of React, which is **JSX**. We'll look at how React's innovative **virtual DOM** helps deliver exceptional performance and an excellent developer experience. We'll consider **separation of concerns** and discuss how React requires you to rethink how you separate your concerns. With these core concepts settled, we'll look at different ways that you can declare React components. And we'll close out this short page by creating our first React components.

## React vs. MVC
Perhaps you're familiar with the traditional `MVC model`. MVC stands for **Model-View-Controller**. React doesn't dictate how you handle data flows, routing, or other concerns in your application. It focuses on being a simple, composable, component library. It's this simplicity that makes React such a powerful and flexible solution to **component-based** app development. So some people say that **React is the `V` in MVC.** In actuality, React can fulfill all three.

                       M                             V                             C
                       |                             |                             | 
                       |                             |                             |
                       ----------------------------REACT----------------------------                  

You can build rich, complex apps with just React. React supports **local component state**, which is a lot like a model, and Flux provides an alternative place to store state outside of React. You can create _components focused on logic_, which end up operating a _lot like controllers_ that you're used to in MVC. This pattern is called **controller views**. A controller view is basically a fancy term for React components that handle **data concerns** and compose other dumb components together. Some people call this separation smart versus dumb components, or container versus presentation components.But in short, **controller views promote reuse and separation of concerns**.

## JSX Introduction
Let's discuss the unique way that **React handles markup called JSX**. React supports an optional **XML-like syntax that's called JSX**. You can use it to handle your markup. It looks almost identical to HTML, and that's why I put quotes around HTML. It's not actually HTML, but it's nearly identical in syntax. There are some minor differences, such as using `className` instead of `class` and `htmlFor` instead of `for`. **Of course, a browser wouldn't know what to do with JSX, so JSX must be compiled down to plain JavaScript.** _`Babel` handles that for us._ So really, JSX is an abstraction over plain old JavaScript calls, and it's completely optional. 

You can use JavaScript to declare your markup if you prefer, but the vast majority of people use JSX because it looks like the final HTML, which makes it easier to write, easier to read, and much more approachable for designers.

```javascript
import react from "react";
function About()
{
 return <h1>About</h1>
}
```
The above snippet is a React component that displays the word About in a header. Now most of this is plain JavaScript, but what's this here in the middle? Well, that's JSX. As you can see, `JSX looks like HTML`, but it's sitting in the middle of your JavaScript. It's not valid JavaScript as is, and that's why JSX has to be compiled into JavaScript so that your browser can understand it. 
```javascript
import React from "react";
function About()
{
 return <h1>About</h1>
}
```
          |
          |**Babel** transpile JSX to a plain function call 
          |
```javascript
function About()
{
return React.createElement('h1', null, 'About');
}
```

Compiling JSX to JavaScript is pretty simple. Babel will transpile our JSX down to a function call. `React.createElement` is a function that will generate the HTML that we specified up above.

### JXS Compile to JS
```html
<h1 color = "Red">Heading Here</h1>
```
                  |
                  |
                  |
```javascript
React.createElement("h1", {color:"Red"}, "Heading Here")
```

The browser will understand this just fine. Here's a slightly more complex snippet of JSX. As you can see, the JSX looks like HTML. Now this JSX compiles down to plain old JavaScript.

As you can see, it becomes a call to `React.createElement`.The function is passed the name of the `tag` that you created, an object that specifies the `attributes` that you'd like to set, and finally, the `markup` that should sit inside. 

This final parameter will contain calls to other elements if you have nested markup. Let's look at another example.

Here I am on [babeljs.io](https://babeljs.io/rep), and I clicked on Try it out so that I could view their REPL. If you come over here to the left, I suggest turning off these other presets that we don't need. The only one you need checked is react for this particular demo. What we're going to do is type out a React component so that we can watch our JSX transpile.
```javascript
function About()
{
  return <div><h1 color="red" className="Example" >Welcome</h1>
    <p>Welcome to the our Website </p>
  </div>
}
```
Transpile to React
```javascript
function About() {
  return /*#__PURE__*/React.createElement("div", null, /*#__PURE__*/React.createElement("h1", {
    color: "red",
    className: "Example"
  }, "Welcome"), /*#__PURE__*/React.createElement("p", null, "Welcome to the our Website "));
}
```
Most people use Babel to transpile their JSX to JavaScript. On the left, let's enter a simple React component. Inside, it will render a header. This call is converted into a call to `React.createElement`. The first parameter is the `tag`. The second parameter contains any `attributes` that I've specified on the tag, such as style, required, event handlers, classes, and so on. This is null since I didn't specify any attributes on my h1 tag. The final argument contains the `child content`, which in this case is the word About.

 To see how attributes are handled, let's add a `className` here called example. Note that I declare `className` instead of class. This is one of the few differences between HTML and JSX. Attributes are passed as the second argument to React.createElement. _They're formatted as an object_. 

Let's add some more markup so I can show nesting. I'm going to wrap this h1 in a div, and inside this div we'll also put in a paragraph that says, This is the about page, and close the paragraph tag. Now we can see the third argument to React.createElement contains a list of child elements. That's why you see the h1 and the paragraph tags are passed as the third argument to the first React.createElement call.
```javascript
function Users()
{
  <table>
    <thead>
      <tr>
        <th>ID</th>
        <th>Name</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>01</td>
        <td>Swati</td>
      </tr>
    </tbody>
     </table>
  
}
```
```javascript
function Users() {
  /*#__PURE__*/
  React.createElement("table", null, /*#__PURE__*/React.createElement("thead", null, /*#__PURE__*/React.createElement("tr", null, /*#__PURE__*/React.createElement("th", null, "ID"), /*#__PURE__*/React.createElement("th", null, "Name"))), /*#__PURE__*/React.createElement("tbody", null, /*#__PURE__*/React.createElement("tr", null, /*#__PURE__*/React.createElement("td", null, "01"), /*#__PURE__*/React.createElement("td", null, "Swati"))));
}
```

I'll paste in a more complex example. This shows a table structure being compiled down into multiple nested calls to React.createElement. The XML-style syntax of JSX has the benefit of **balanced opening and closing tags**. This helps make trees easier to read than functions calls or object literals. So yes, you can avoid JSX if you want to do it the hard way and write the JavaScript yourself, but JSX is _easier to read_, _easier to type_, and it's much more _friendly to designers_, so I recommend using JSX. 

Create-react-app will automatically transpile our JSX for us via Babel so that we don't have to worry about it. React's JSX supports _inline styles_ as well. Inline styles are declared by passing a JavaScript object to the style property. That's why you see two sets of curly braces here.
```javascript
function About()
{
return (
<h1 style = {{
color: "red",
backgrounColor: "#000000",
height: 20
 }}>
About
</h1>
)
}
```
Note that properties are CamelCased. That's why the background color is `backgroundColor` instead of `background-color` here. And note that I don't specify the height in pixels. It's inferred. If you want to use units other than pixels, then you can specify the value as a string with the desired unit. But remember, this styling approach is totally optional. You can use plain CSS with React. 

It's not recommended to use React's inline styles as your primary styling approach; however, the style attribute can be useful for occasional use when assigning dynamic styles. So let me summarize some key differences between HTML and JSX. 

* class is className,
* for is htmlFor, 
* attributes are CamelCased. Example - tabindex -> tabIndex

So, for instance, instead of being all lowercased, tabIndex is CamelCased. And there are other benefits to JSX too. In JavaScript, we enjoy clear error messages that point us toward the line number where the error occurred. But think about HTML. When you make a typo in HTML, things often just silently fail. Browsers were designed from the beginning to be very liberal in what they accept, but it's a lousy place to be writing any kind of logic because when you make a typo in HTML you typically have no idea what line failed. Contrast that experience with working in JSX. Since JSX is JavaScript, when you make a typo, the JSX often won't compile. It will throw an error and reference the exact line where the error exists. If you forget to close a tag, it will throw an error at that line. This is a huge win. **JSX honors the philosophy of fail fast, fail loudly**. This helps make debugging much easier by drawing attention to mistakes on specific lines as early as possible.