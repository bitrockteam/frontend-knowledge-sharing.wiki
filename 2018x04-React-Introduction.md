Install the official CLI and start a new react project

```bash
npx create-react-app my-app
cd my-app
npm start
```

create-react-app create the webpack config for run and build the app.
Now you have an hot reload server on localhost:3000
Then find the src folder and start coding your React app!
In this repo you can find all the user guide you need to set up your custom react app.
https://github.com/facebook/create-react-app

## REACT
The cli already append to the DOM the main React element, the <App /> component.
```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';
ReactDOM.render(<App />, document.getElementById('root'));
```
now see how is made a react component
### Component and Lifecycle
To create a React component extend che React.Component class to have access to the lifecycle methods.
In this example we only use the render() method, the only required method in a class component.
In the render method you return the template of your component or children.

```javascript
import React, { Component } from 'react';
import './App.css';

class App extends Component {
  render() {
    return (
      <div className="App">
        <header className="App-header">
          <h1 className="App-title">Welcome to React</h1>
        </header>
      </div>
    );
  }
}

export default App;
```
In your component class you can define your own methods or overwrite the lifecycle methods:

```javascript
class LifeCycle extends Component {
  constructor(props) {
    super(props);
    this.state = {
      name: 'Danny',
    }
  }

  componentDidMount() {
  }

  shouldComponentUpdate(nextProps, nextState) {
    return true
  }

  componentDidUpdate() {
  }

  changeName = (name) => {
    this.setState({name})
  };

  render() {
    const { name } = this.state;
    return (
      <div>
        {name} Abramov
        <button onClick={() => changeName('Dan')}>change name</button>
      </div>
    );
  }
}

export default LifeCycle;
```
setState() enqueues changes to the component state and tells React that this component and its children need to be re-rendered with the updated state.

#### PureComponent
React.PureComponent is similar to React.Component. The difference between them is that React.Component doesn’t implement shouldComponentUpdate(), but React.PureComponent implements it with a shallow prop and state comparison.

Full guide of component lifecycle: 
- https://reactjs.org/docs/react-component.html
- http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/

### Props
You can pass a Props to a component. Props are Read-Only.

```javascript
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

function App() {
  return (
    <div>
      <Welcome name="Sara" />
      <Welcome name="Cahal" />
      <Welcome name="Edite" />
    </div>
  );
}
```

Link to components props docs: https://reactjs.org/docs/components-and-props.html
