# Setting Deep State

This post assumes that you already know how to work with state and use the setter function `setState()` to update it in the components.

I wanted to highlight the usefulness of the spread operator `...` to update a deeply nested key/value pair in state so it doesn't override all of state.

If you have the following state:
```javascript
state = {
   theme: light,
   userInfo: {
      name: "Ricardo",
      username: "Rj",
      location: "Denver",
   }
}
```
And try to update it with:
```javascript
this.setState({
   userInfo: {
      username: "Arjay",
   }
)}
```
The end result would be:
```javascript
state = {
  theme: light,
   userInfo: {
      username: "Rj",
   }
}
```
So, usually when you update state you can just put in the state you'd like to update, however, because this one is nested inside `userInfo` that means we have to use the spread operator `...` in order to accomplish the results we expect:
```javascript
this.setState({
   userInfo : {
   ...this.state.userInfo,
   username: Arjay,
   }
)}
```
This way we get the results we are looking for:
```javascript
state = {
   theme: light,
   userInfo: {
      name: "Ricardo",
      username: "Arjay",
      location: "Denver",
   }
}
```