# Props, State, Lifecycle Methods, and Keys

## Intro

In the previous module, we created our first React components. We utilized custom routing and a centralized header to support client-side navigation. Now it's time to discuss the tools that we need to create more dynamic components. First, in this page, we'll discuss: 
* `props`, which allow you to pass data to your components, 
* `state`, which allows you to declare local data in your component that can change over time. 
* React's multiple `lifecycle` methods for class-based components. 
    
    Lifecycle methods allow us to:
1. initialize class components 
2. attach behaviors at specific points in time. 
3. handle dynamic child components by assigning keys to elements. 


## Props and State

**Data for a React component is held in two places, props and state.Props is short for properties.Props allow you to pass data down to child components.Props look like HTML attributes.**
```javascript
function Avatar(props){
return <img src={"images/" + props.username}/>;
}
```

Here's an example component called Avatar. 
This component assumes that a username prop is passed in, so I say `props.username` to reference that prop. 
If this were a class component, then I would say `this.props .username`. 
```javascript
<Avatar username="Swati"/>
```
And here's an example of passing a prop to the Avatar component. So, note that props look a lot like HTML attributes.
```javascript
<Avatar username={username}/>
```
 I could also pass a variable in by wrapping the variable in curly braces. 

And here's an important point: **props are immutable.** Since they're passed down from the parent, they're effectively owned by the parent, so you can't change props. If you want to change data that's passed in on props, you typically call a function passed in from the parent. 

So, what if you want to hold data that changes over time? Well, that's what `state` is for.

The second place that a React component holds data is state. Unlike props, **state is mutable**, so state is used full for holding data that your component needs to change over time. 

A common example is values for form fields. However, you don't set state directly. Instead, you call `setState` to change state within class components, or you can use the `useState` or `useReducer` Hooks in function components. 

 But as an example, to access a username stored in state, I'd say `state.username` in a function component or `this.state .username` in a class component. 
```javascript
class Example extends Component{
constructor(props){
super(props);
this.state= {name: ""};
}
onChange(event){
this.setState({name: event.target.value});
}
render(){
return <input onChange={this.onChange} value={this.state.name}/>
}
}
```
Here's an example of handling state in a class component. If I want to hold a value in state in a class component, I can initialize the state in the constructor. Note that I need to call super(props) first in the constructor. In the onChange function, I'm calling setState to set the value and state to the value that was just typed in the input declared down below. 
```javascript
class Example extends Component{
state={name: ""};

onChnage(event){
this.setState({name:event.target.value});
}
render(){
return <input onChange={this.onChange} value={this.state.name}/>;
}
}
```
Alternatively, in a class component, I can also declare state using a class field. I recommend this approach since it avoids having to declare a constructor. As you can see, this requires less typing. We'll implement both props and state in upcoming clips.

## Lifecycle Methods

Each React class component has a lifecycle, so there's a list of functions that allow you to run code at various parts of the component's lifecycle. 
* Again, note that these special methods only exist on class components.
* You can do similar things on functional components using a different feature called `Hooks`.

Let's quickly explore when and where each of these lifecycle methods are called and consider why each is useful. The constructor is called before the component is mounted, so this function is a great spot to initialize state and bind event methods. However, as I showed in the previous section, you don't have to use the constructor to initialize state, and, in fact, I prefer to avoid it since it's a little less typing. 

Render runs any time that state or props change. Render typically returns your JSX, but you can also return arrays, strings, numbers, Booleans, or null. So, in this function, you declare what your component outputs. And note that this method is only required on class components. 

With function components, whatever you return is assumed to be what your component should render. Note that your render function should be pure, so it shouldn't modify state or directly interact with the browser.

 **`ComponentDidMount` runs immediately after the component is mounted.** By the time this function is called, the component's DOM exists. So, this is a handy spot to access the DOM, set up subscriptions, integrate with third-party frameworks, set timers, and make HTTP requests. **You can also safely call `setState` in this lifecycle method.**

`ComponentDidUpdate` is invoked immediately after the component's updates are flushed to the DOM, so this isn't called on initial render. This function allows you to operate on the DOM immediately after the component has been updated and re-rendered in the DOM. 

`ComponentWillUnmount` runs just before a component is unmounted from the DOM, so this is a good place to clean up by destroying any related resources, subscriptions, or DOM elements that were created when the component was mounted. This isn't a complete list, but these are the lifecycle methods that you're most likely to use.
![React_Lifcycle](https://user-images.githubusercontent.com/56973605/78452074-d5182700-76a6-11ea-868c-3ae36fa04596.jpeg)



## Demo: Lifecycle Methods and State

Alright, enough concepts. Let's get back to coding and try out state and lifecycle methods. To create our first state and lifecycle method, let's create a page to display course data from our mock API. Under components, let's create a new file and call it CoursesPage.js. Let's create this component as a class. So, we will import React from react and then say class CoursesPage extends React.Component. Remember, with class components, we need to declare the render method, and this will declare what our component renders. To start, let's return a header that says courses and add our export default at the bottom. Be sure to hit Save. And now, let's jump over to Header. Inside of Header, we can add another link. Put the pipe in, the anchor, the href. This will go to courses, and the text will say Courses. And I hit Save. Prettier puts it on a separate line for me. Also notice that Prettier puts in a space within curly braces. This is a way to put in a non-breaking space within JSX. Next, we need to update our App component so that it will handle the routing for this new page that we just set up. We need to input the CoursesPage and then add another route check down here in the getPage function. I'm going to copy the AboutPage and change the path, as well as what it returns. Let's check out the browser. If you're not running the app, be sure to open the command line and run npm start. And now we can see our new link displays as expected, so our Courses page is displaying, and we can navigate between. Although I did want to put courses in the middle, so let's go back to Header and make courses the second link instead of the last link. Now I can take off this final pipe. Hit Save. There we go. I like that order better. Now that the Courses page is displaying, let's display a list of courses in a table. To do that, let's go over to CoursesPage, and we're going to import a function from the course API file. And I'm going to show you a trick in VS Code to handle the import. I'm going to say import statement, and when I hit Enter, notice that it puts me over here on the right-hand side first. Here I can put in the path to our API file, which is courseAPI. And now, watch. When I hit Tab, it takes me over to that left-hand side so that I can declare my named import, and what it gives me is a short list of the exported functions from that file. So I get autocomplete support because I entered the right-hand side first. Nice little touch. So this function will allow us to call our mock API and will return a list of courses. Let's store the list of courses in state. In class components, we can initialize state in the constructor. We haven't declared a constructor yet, so let's do that. The constructor accepts props as an argument, and the first argument that we have to specify within the constructor is super(props). This ensures that the base class's constructor runs first. After that's happened, then we're ready to declare our state, which we can do by saying this.state. We can declare our state as an object. For our state, we want to have an array of courses. I'll hit Save so Prettier cleans that up. We can see that our linter is warning that we've imported getCourses, but we haven't put it to use yet. We'll do that in a moment. Now, this constructor approach works just fine, but you don't have to declare a constructor in a class component to declare state. We can actually omit the constructor and use a class field syntax instead, which looks like this. Quite a bit less code, and it's less error prone as well since we don't have to remember to call super(props) in the constructor. For the next step, what we'd like to do is request a list of courses when this particular component loads. To do that, we need to declare our first lifecycle method. Since we want to set some state when the page loads, let's use componentDidMount. When you start to type the word component, you can see other lifecycle methods that might be of interest to you in other scenarios, but we want componentDidMount, which is called immediately after the component is mounted, as we can see in the autocompletion support. This is the proper lifecycle method for making API calls. The component must be mounted before we call setState. Since the component is mounted by the time this is run, we know that we can set state in here. We're going to call getCourses to get that list of courses. And remember, if we go over to courseApi, we're using fetch to make our API calls within this file. Fetch has a promise-based API, and with a promise-based API, you declare a .then function to handle the response. Promises are a way to handle asynchronous calls, and they're built into JavaScript. Promises represent a future value. To handle or resolve promise, you call .then, so that's why I'm calling dot then right here. The function that I declare here will be called when the API call is completed. The getCourses API call returns an array of courses, so this anonymous function is going to receive an array of courses. So here on line 11, our API call is completed, and we have a reference to the array of courses that was returned from the API. This means that we're ready to set state. So you might think that we could set state by doing this, by saying this.state .courses are equal to courses. But don't do this. And in fact, if I try to do this, I get a helpful error message. Do not mutate state directly. Use setState instead. The built-in ESLint configuration in create-react-app is here to help us out. Instead, what we should do is call setState, so we will call this.setState. SetState accepts an object that describes the new properties that we'd like to set in state. What we want to do is set courses to the courses that we just received, so we specify an object inside the setState call and set the courses property to the courses that we just received. And note that setState calls only update the properties that we declare inside the call to setState. So, this call only sets course data. If there were other data stored in state on this component, it would be unaffected by the code on line 11. Now, there are a couple of tweaks that we can make to this code. First, we could use an arrow function instead of this anonymous function, so we could declare our function using an arrow like this. And when I hit Save, Prettier will remove the parentheses around courses since there's a single argument to the arrow. Parentheses can be omitted on arrows if there's a single argument. Arrow functions offer a more concise syntax. With an arrow function, we can omit the function keyword, as well as the parentheses around the argument when there's a single argument. We can also omit the curly braces using what's called the concise arrow syntax. So this code now becomes a one liner. This line says get courses from the API, and when the API call completes, store the array of courses in state. We've configured the state and lifecycle methods that we need to display course data, so in the next clip, let's render the list of courses in a table.

Demo: Display Array in a Table via Map
Now we have the data that we need, so let's render the list of courses in a table. To do that, let's come down here below our h2 and declare a table tag, and we'll give that table a className equal to table so that Bootstrap styles our table nicely. We'll put in a thead to wrap our table's header, and then for the header row, we'll put in three headers. We'll display the title, the author's ID, and the category. Now that we've declared the thead, let's declare the tbody. Inside here we have an interesting question. Now we need to iterate over that list of courses and display a row for each course. To do this, we can use a built-in JavaScript function called map. And since we are within JSX, we need to begin by putting in a curly brace to say I want to write some JavaScript right here. So how do we iterate over an array? In React, people typically use JavaScript's map function to iterate over arrays. Map is on JavaScript's Array.prototype, so that means that you can call map on any JavaScript array. There's a long list of JavaScript array methods documented on MDN. We're going to iterate over this.state .courses and call map on that array of courses. Map expects us to pass it a callback function, which we'll declare using an arrow function. Inside here, we can return a table row for each one of the courses. For the first table data, we'll be outputting the course's title, so we'll say course.title. And I'm going to hit copy to copy two more here. Here we'll output the course's author ID, and finally, the course's category. Notice again that we have a linting error right here because we have adjacent JSX elements. So, to resolve this issue, we can put in a fragment syntax around all of our JSX. And now, when we hit Save, Prettier reformats, and we have a valid HTML table ready to render. Map returns a new array. We're mapping over the array of courses, and for each course returning a table row. I'm using an arrow function here. And there are two benefits to using an arrow function here instead of an anonymous function, which would look like this. First, the arrow function requires a little less code, but more importantly, if you reference the this keyword inside an arrow function, it will automatically inherit the enclosing scope. We're not currently calling any instance methods inside our map call yet, but if we were, the arrow function means that the this keyword will reference the component's instance as expected. Why? Well, because arrow functions don't have their own this context, so they always inherit the this context of the enclosing scope. So I'm going to undo that change, and we'll keep the arrow function here. And in React, people typically declare the body of the map right here in line, but if you wanted, you could extract the body of this function out to a separate function called render course row if you prefer. That would look like this. Notice that the renderRow function is automatically passed the course. We don't have to explicitly pass it because JavaScript passes the course to renderRow automatically for us. You could even go further and declare a separate row component that renders a row if you like. Let's check the browser and see if this works. Hey, look at that. We've got our table of courses. I'm going to undo the separate function since I recommend declaring inline. It's a more common approach and a little bit less code, but again, you can do whichever you prefer. Trust me, you'll quickly get used to reading inline map functions like this. Let's check the browser, and it's still working as expected. However, if we open the DevTools, we can see that there's a warning down here. In the next clip, let's resolve this.

Keys
When you're creating multiple child components dynamically, it's important to provide a key for each child component. As children are added and removed, React uses the key to ensure that child components are properly reordered or destroyed. So in this example, I'm using JavaScript's map function to iterate over an array of courses. I'm specifying the course's ID field as the key. The key is often the primary key for the corresponding database record, but it doesn't have to be. You just need to declare a unique ID for each specific record. And the ID doesn't need to be globally unique. It only needs to be unique to the array that you're iterating over. The important thing is the ID shouldn't change over time because React will use it to track each record in the array. A common mistake is to just use a counter or the index from map to assign the key. That's not ideal since the index will change when a row is removed or reordered. Think of the key like an ID in a database. It shouldn't change once the page is loaded. If you open up the DevTools, you can see that a warning is being thrown that each child in a list should have a unique key prop. That's because we need to add a key to each table row. Each table row is going to need a key because when we create multiple instances of a given element using React components, React needs a key so that it can keep track of these different elements. This way, as we remove and add elements, React can maintain proper state to make sure that the ordering of these elements doesn't get destroyed as we re-render the application. So we need to declare a key on the top-level element that's being rendered within our map call, so we'll add a key prop and set it to course.id. Typically, you'd use a primary key from the database as a key, and we're using the ID for the course since this is a unique key that we can rely upon that won't change over time. And remember, the key only needs to be unique for the array, not globally. Hit Save, and we should be set now. If we come back over to the browser, the warning is gone. Our app is looking great. Time for a summary.

Summary
Let's wrap up this module by reviewing some of the new concepts that we put to use. Props give us an elegant way to pass data down to child components. Props look a lot like HTML attributes. State is where we store mutable data in our components. We'll use React state more in upcoming clips. The various lifecycle methods give us many options for bootstrapping our components. They allow us to run our own code at different points in a class component's lifecycle. And when you're iterating over an array, you need to specify a unique key for each record. This way, React can track each unique record's position in the array. This is a performance optimization since it helps React update the DOM in the most efficient manner. Next up, it's time to discuss other important React concepts and features including Hooks, component composition, and PropTypes.