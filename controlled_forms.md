# Controlled Forms

In react we have a powerful way to use forms - Controlled Forms. What it means is that the values of form inputs are in the state of a component. This can be the same component the form is on, or a parent/child component. This starts being powerful when you can use the state and pass that information around to other components as needed through props.

In this example we'll have the parent component holding state, which is the information from the form:

```javascript
import React from 'react';
import Form from './Form'
import DisplayData from './DisplayData'
 
export default class ParentComponent extends React.Component {
  state = {
    firstName: "",
    lastName: "",
  }
 
  handleChange = event => {
    this.setState({
      [event.target.name]: event.target.value
    })
  }
 
  render() {
    return (
      <div>
        <Form
          formData={this.state}
          handleChange={this.handleChange}
        />
        <DisplayData formData={this.state} />
      </div>
    )
  }
}
```
And the child component that has the form
```javascript
import React from 'react';
 
export default class Form extends React.Component {
  render() {
    return (
      <div>
        <form>
          <input
            type="text"
            name="firstName"
            onChange={event => this.props.handleChange(event)}
            value={this.props.formData.firstName}
          />
          <input
            type="text"
            name="lastName"
            onChange={event => this.props.handleChange(event)}
            value={this.props.formData.lastName} />
        </form>
      </div>
    )
  }
}
```
Couple things to keep in mind. The name property in the input has to match the state in the parent component, that way when you do `[event.target.name]: event.target.value` in the `setState()` function, they match. Also, I am passing the whole state to the DisplayData component but you don't have to if you have state in there that's not related to the form or what you want to display. In this example there are only first and last name.

The display data component can look something like this:
```javascript
import React from 'react';
 
export default class DisplayData extends React.Component {
  render() {
    return (
      <div>
        <h1>{this.props.formData.firstName}</h1>
        <h1>{this.props.formData.lastName}</h1>
      </div>
    )
  }
}
```
As you can see, it looks pretty clean when accessing the inputs instead of the uncontrolled form of doing things : `event.target.children[0].value` and changing the index for the input you want to select. Also note that `.value` works for `<input>`, `<textarea>`, and `<options>` in a `<select>`. For `<input type="checkbox">` and `<input type="radio">`, we can use `.checked`