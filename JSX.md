JSX is adds XML to Javascript. It is used in React to make it much easier to use. You don't need to use JSX with React but like I stated earlier it makes it easier. The following is an example written not written in JSX.

```
class Hello extends React.Component {
  render() {
    return React.createElement('div', null, `Hello ${this.props.toWhat}`);
  }
}

ReactDOM.render(
  React.createElement(Hello, {toWhat: 'World'}, null),
  document.getElementById('root')
);
```
From a JS side it doesn't look that bad. However, it looks much better using JSX and much easier to follow and read 
```
class Hello extends React.Component {
  render() {
    return <div>Hello {this.props.toWhat}</div>;
  }
}

ReactDOM.render(
  <Hello toWhat="World" />,
  document.getElementById('root')
);
```
These outputs are exactly the same the only difference is how they are written. The biggest difference is that in the JSX version we do not have the parameters that are needed instead we can use basic HTML tags like
```
<div>
```
to make it easier to find issues and be more expletive in our code.

Code from: https://reactjs.org/docs/react-without-jsx.html