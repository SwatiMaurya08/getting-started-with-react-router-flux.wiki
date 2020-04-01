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


## Virtual DOM

Let's discuss an important React feature called the _virtual DOM_. I think it helps to start with a story. Imagine that I do professional photography. I have a complicated stage setup like you see here. Now I have an assistant who sets up all these lights, and it's a lot of work for him to get all this in the right spot. I could just show him a picture like this so that he knows how I need the lights set up. But here's the thing. Since the lighting setup is generally the same day to day, the most efficient thing for him to do is to compare my desired setup to the current setup. I likely want nearly the exact same setup, but without this one light or with this one light added. Obviously, the most efficient thing for him to do is to compare the current setup to my desired setup. But what if he didn't try doing that comparison? What if instead he ended up tearing everything down and rebuilding it blindly based on my picture? That would be a lot of time-consuming manual setup, and that would be quite slow. In the same way, **React's virtual DOM saves time**. Just like the stagehand manually setting up these lights, _updating the DOM is slow_. **So to minimize updates to the DOM, React's virtual DOM compares the current state of the DOM with the new desired state and then determines the most efficient way to update the DOM**. See, updating the DOM is an expensive operation. And by expensive, I mean that it requires a lot of processing because redrawing a large section of the DOM is inefficient. React recognizes this problem, which is why they created an _abstraction over the DOM called the virtual DOM_. 

Traditional two-way binding approaches don't have a virtual DOM, so when state changes, they immediately update the DOM to reflect new state. In contrast, React monitors the values of each component's state, and when a component state changes, React compares the existing DOM state to what the new DOM should look like. It then determines the least expensive way to update the DOM. This sounds complicated, but it's all behind the scenes. This approach avoids layout thrashing, which is when a browser has to recalculate the position of everything when a DOM element changes. There's nothing extra that you have to do to enjoy this performance benefit. When you update a component's state, it happens automatically. The comparison happens in memory, so it's very fast. For an example of how the virtual DOM helps, many traditional frameworks say, oh, it looks like this array has changed, so I'll just iterate over the array and redraw the entire table. That's a real problem if you have a thousand row table and you end up removing a row. Instead, React compares the old state to the new state to determine the cheapest way to make the change. So React simply removes the row that was just deleted from the DOM. This is much less expensive than redrawing the entire table. And it's hard to argue with the results. Khan Academy transitioned from Backbone to React. Notice how much smoother the React version renders. This graphic shows how React and Backbone behave when a computationally expensive operation is performed. Note that the Backbone version is choppy, whereas the React version is smooth. This is because React is only updating the DOM with the text that the user is typing, while Backbone is rendering everything from scratch on each change. This makes React much more efficient. The virtual DOM isn't merely about performance.**React also offers synthetic events**. Synthetic events abstract away browser-specific event quirks and allow React to optimize the performance of attaching event handlers for you behind the scenes. This means in React you can attach event handlers to each row in a table, and React will intelligently attach the event handler at the highest level for performance reasons. 

The virtual DOM also allows React to render on the server where no DOM exists at all. And because the DOM is abstracted away, React can even be used for implementing components in native applications using React Native. In summary, the virtual DOM is fundamental to React's performance and flexibility.

## Rethinking Separation of Concerns

Now, the idea of putting HTML in your JavaScript may seem wrong to you at first. Doesn't this totally ignore separation of concerns? Well, let's explore that argument for a moment. If you've been doing front-end development for long, you may have worked with Angular, Ember, or Vue. It likely never occurred to you, but these frameworks effectively put JavaScript in HTML. Angular uses ng-repeat to add looping logic to HTML. Ember uses handlebar-style syntax to effectively add JavaScript in HTML, and Vue does something similar, using v-for="user in users". Each of these syntaxes are functionally equivalent even though they look very different. But the bottom line is each of these are effectively putting JavaScript in your HTML. Though unfortunately, notice that you have to learn a proprietary domain-specific language to work with any of these. So you have to ask, instead of effectively putting JavaScript in your HTML, why not put HTML in your JavaScript instead? That's what React does with JSX. So JSX isn't really that wild an idea. It's simply the polar opposite of the mindset that's been so popular over the last few years. 

Instead of enhancing HTML to support simple logic, data binding, and looping semantics, with React, you use JavaScript to define your markup. And this has some clear advantages since JavaScript is a far more powerful technology than HTML. This means that you can enjoy all the power of JavaScript when composing your JSX. Here's an example of me using JavaScript's map function to map over an array of users. Notice that I didn't have to learn any new syntax. This is just plain JavaScript. Regardless of technology that you use, you don't really have separation of concerns. HTML and JavaScript haven't really ever been separate anyway. Sure, one is a markup language, and the other is a programming language, but to create any significant app, these two technologies must be carefully kept in sync. Think about this. In server-side languages such as Java or C#, we have the luxury of strongly typed interfaces. These interfaces allow us to separate concerns, but enforce a common interface that must be implemented. However, keeping JavaScript and HTML in sync is tricky, and it's a source of many bugs. It's tricky because there's no explicit interface between HTML and JavaScript. You have to manually keep these two technologies in sync, or your application will crash. And often, when these two get out of sync, the application fails in unpredictable and hard-to-debug ways. So instead, with React, we need to change the way that we think about separation of concerns. Many of us have been taught to think about JavaScript, CSS, and HTML as separate concerns, but they're not. They're fundamentally intertwined. 

Putting them in separate files merely separates technologies, but not their concerns. Because the real concern is a single feature in our user interface, such as a button, a date picker, or a modal. These components may each use HTML, JavaScript, and CSS to work, but those three technologies must be carefully composed for our actual concern, in this case the button or the date picker, to actually work as expected. So React acknowledges that our actual concern is the component, and thus, it places JavaScript, HTML, and, optionally, CSS all in the same file. So in React, you think about your component as the concern that's worth separating, and the nice thing is you can open a single file and trust that changes that you make there are specific to that one file. So, in summary, HTML and JavaScript are totally intertwined concerns. Putting them in separate files fails to separate concerns. It's merely a separation of technologies. _JSX acknowledges the tight coupling of HTML and JavaScript_, and thus allows you to compose your HTML in a JavaScript file using JSX. As you'll see, _this integration of intertwined concerns actually makes debugging easier_.

## Four Ways to Declare Components

Okay, this sounds crazy, but there's currently at least four common ways to declare React components today. There's `createClass`, `ES class`, `function components`, and `arrow functions`. Let's review each of these approaches, and along the way I'll clarify the styles that we're going to use in this course. 
```javascript
var HelloWorld = React.createClass({
render:function() {
return(
<h1>Hello World</h1>
);
}
});
```
_React.createClass_ was the original way when React was first launched, and it works great in ES5, which is the version of JavaScript that's been around since 2009. Or course, you can still use this style today, but most people prefer to use more modern approaches, so we're not going to use this style in the course. 
```javascript
Class HelloWrold Extends React.Components
{
consturctor(props)
{
super(props);
}
render()
{
return(
<h1> Hello World</h1>
);
}
}
```
Today, JavaScript has classes built in. Here, I'm declaring a React component using a JavaScript class. Notice that I use the extends keyword to extend React.Component. You can optionally initialize state in the constructor. And you declare what JSX it should return via the render method. We'll use this style for some of our components in the course. 
```javascript
function HelloWorld(props)
{
return(
<h1>Hello World</h1>
);
}
```
A third option is to declare a `function component`. _This has a simpler syntax_. React assumes that the return statement is your render function. **The only argument is the props that are passed in**. We'll create many function components in our app. 
```javascript
const HelloWorld = (props) => <h1> Hello Wrold </h1>
```
You can also create functions via the arrow function syntax. This allows you to use the concise arrow syntax. With the concise arrow syntax, you can omit the return keyword if the code on the right-hand side of the arrow is a single expression. If you have multiple lines of JSX, then you can wrap the JSX in parentheses, and that makes it a single expression. That said, you don't have to use an arrow function, so feel free to just use the function keyword that I showed on the previous slide if you prefer. **Also, in modern JavaScript, the var keyword should be avoided.Instead, we should use let or const**. For React components that use arrow functions, use const to ensure that the component isn't accidentally reassigned.

## Class vs. Function Components

It's recommended to use functional components instead of class components when possible, so let's discuss why we should prefer function components. Plain functions are generally preferable to classes since they're 
* easier to understand. 
* They eliminate class-related cruff like the extends keyword and the constructor. 
* Function components avoid the annoying and confusing quirks with JavaScript's this keyword, so function components are 
  easier to understand.
* Dumping classes also eliminates the need for binding.
* Functional components transpile smaller than class components, and they produce less code when run through Babel.
* Functional components require less code.
* This translates to less noise. 

As I discuss in my clean code course, great code maximizes the signal-to-noise ratio. You can go a step further on simple components. With a single-line return statement, you can omit the return and the parentheses. If you destructure your props in a functional component, then all the data that you use is now specified as a simple function argument. This means that you get improved code completion support compared to class-based components. We all know that a function that takes a lot of parameters is a code smell, and when you use destructuring in your function components, the argument list clearly conveys your component's dependencies. Thus, it's easy to spot components that need attention. And since functional components are pure functions, your assertions are very straightforward. Given these values for props, I expect them to return this markup. 

Function components offer improved performance as well. As of React 16, there's no instance created to wrap them. Finally, classes may be removed in the future from React's core. With React Hooks, function components can handle virtually all use cases. So for all these reasons, prefer writing functional components over class components. So let me summarize when you should use class components versus functional components. The answer depends on which version of React you're using. With React versions lower than 16.8, function components lack some key features. _Only class components can support state, refs, and lifecycle methods like componentDidMount_. _So, before 16.8, you'll need to use class components if you need state, refs, or lifecycle methods_. **React 16.8 added a feature called Hooks**. _With React Hooks, you can use function components for almost everything_.

 At the time of this recording, there's only two things that function components can't do, which is `componentDidError` and `getSnapshotBeforeUpdate`. Both of these are rarely used, so otherwise, you can use function components everywhere else. In summary, regardless of your React version, it's recommended to use function components when possible. And if you're using React 16.8 or newer, which we are in this course, then you can use function components for nearly everything, thanks to the power of Hooks. That said, in this course, I'm going to use both class components and function components since many people still work with class components, and you'll find plenty of examples of class components in older applications. We'll also use function components with Hooks a little later in the course. Now let's wrap up with a summary.

## Summary

In this module, we discussed two foundational concepts in React. _JSX looks like HTML in your JavaScript, and it compiles down to JavaScript_. This may seem like a bad idea, and it honestly did to me at first, but in the next module, we'll put JSX to work, and I suspect you'll grow to really appreciate the **compile-time error checking and colocation with related variables for rapid app development**. And the virtual DOM provides **exceptional performance by carefully diffing current state with future state and updating the DOM strategically in the most efficient way**. As you'll see, **it also enables a simple mental model**. _In React, there's a clear separation between data and the DOM_. **The DOM is merely a representation of current state. This makes apps easier to understand and test**. **And the synthetic event system gives us performance for free by doing the right things behind the scenes and abstracting away browser quirks**. _Finally, the virtual DOM enables other innovations like simple server-side rendering and support for building mobile apps via tools like React Native_. 

Finally, you can declare React components using either a `class or a function`. We'll use both styles in this course, but it's recommended to prefer function components since functions are generally easier to create and maintain. So that's React in a nutshell. Now it's time to dive in and start writing some React components. In the next module, we'll create our first components and see how easy it is to compose components together to create complex and easily maintainable web apps.