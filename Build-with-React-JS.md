### [Resource](buildwithreact.com)
## JSX
* JSX is a preprocessor step that adds XML syntax to JavaScript. You can definitely use React without JSX but JSX makes React a lot more elegant.

* You'll notice that React uses className instead of the traditional DOM class. From the docs, "Since JSX is JavaScript, identifiers such as class and for are discouraged as XML attribute names. Instead, React DOM components expect DOM property names like className and htmlFor, respectively."
```JavaScript
<div className="red"> Children Text </div>
<MyCounter count={3+5} />;

// here we set the scores attribute below to JavaScript object
var gameScores = {
   player1: 2,
   player2: 5
};
```
***

## Controlled Input
```JS
var ControlledInput = React.createClass({
  getInitialState: function() {
    return {
      value: "Hello!"
    };
  },
  
  handleChange: function(evt) {
    this.setState({
      value: evt.target.value
    });
  },
  
  reset: function() {
    this.setState({
      value: "Hello!"
    });
  },
  
  alertValue: function() {
    alert(this.state.value);
  },
  
  render: function() {
    return (
      <div>
        <input value={this.state.value} onChange={this.handleChange} />
        <button onClick={this.reset}>Reset</button>
        <button onClick={this.alertValue}>Alert Value</button>
      </div>
    );
  }
});

var UncontrolledInput = React.createClass({
  reset: function() {
    this.refs.input.getDOMNode().value = "Hello!";
  },
  
  alertValue: function() {
    alert(this.refs.input.getDOMNode().value);
  },

  render: function() {
    return (
      <div>
        <input ref="input" defaultValue="Hello!" />
        <button onClick={this.reset}>Reset</button>
        <button onClick={this.alertValue}>Alert Value</button>
      </div>
    );
  }
});

React.render(
  <div><ControlledInput /><UncontrolledInput /></div>,
  document.body
);
```
```JS
<DashboardUnit data-index="2">
   <h1>Scores</h1>
   <Scoreboard className="results" scores={gameScores} />
</DashboardUnit>;
```

***

```JavaScript
var ipsumText = 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer nec odio. Praesent libero.';

React.render(
  <div class="box">
    <div><a href="#" className="button">Button</a></div>
    {{ipsumText}}
    
  </div>,
  document.getElementById('impl')
);
```

## Components
* Components have one requirement; they must implement render
* When a component is rendered, it can access its "props" using this.props

```JavaScript
// Create a component named MessageComponent
var MessageComponent = React.createClass({
  render: function() {
    return (
      <div>this.props.message</div>
    );
  }
});

// Render an instance of MessageComponent into document.body
React.render(
  <MessageComponent message="Hello" />,
  document.body
);
```

***

```JavaScript
var VacancySign = React.createClass({
  render: function() {
  var text;
  text = this.props.hasvacancy ? 'Vacancy' : 'No Vacancy';
    return (
      <div>{{text}}</div>
    );
  }
});// Create your component here

// Once you create your component, render your component and try both states.
React.render(
  <VacancySign hasvacancy={false} />,
  document.body
);
```
## Events
```JavaScript
var BannerAd React.createClass({
  onBannerClick: function(evt) {
  // codez to make the moneys
  },

  render: function() {
  // Render the div with an onClick prop (value is a function)
  return <div onClick={this.onBannerClick}>Click Me!</div>

});
```

***
```JavaScript
// This one's a little tricky! Comments inline.

var ChildComponent = React.createClass({
  render: function() {
    return (
      <div>
        <div className="prompt">Add a click handler to this button so that when clicked, performMagic is called in the parent component.</div>
        {/* Props can be any valid JavaScript expression, including functions. When this button is clicked, it calls the given function, which happens to be performMagic in the parent component. */}
        <button onClick={this.props.onMagicClick}>Do Magic</button>
      </div>
    );
  }
});

var ParentComponent = React.createClass({
  performMagic: function() {
    alert('TAADAH!');
  },

  render: function() {
    return (
      <div>
        {/* Notice how we're passing a function as a prop to ChildComponent */}
        <ChildComponent onMagicClick={this.performMagic} />
      </div>
    );
  }
});

React.render(
  <ParentComponent />,
  document.body
);
```

## State
*  key difference between props and state is that state is internal and controlled by the component itself while props are external and controlled by whatever renders the component

```JavaScript
var CowClicker = React.createClass({
  getInitialState: function() {
    return {
      clicks: 0
    };
  },

  onCowClick: function(evt) {
    this.setState({
      clicks: this.state.clicks + 1
    });
  },

  render: function() {
    return (
      <div>
        <div>Clicks: {this.state.clicks}</div>
        <img
          src="http://s3.bypaulshen.com/buildwithreact/cow.png"
          onClick={this.onCowClick}
          className="cow"
        />
        <p>Click the cow</p>
      </div>
    );
  }
});

React.render(
  <CowClicker />,
  document.body
);
```

***

```JavaScript
var Board = React.createClass({
  render: function() {
    var className = "board";
    if (this.props.selected) {
      className += " selected";
    }
    return (
      <div className={className}>
        {this.props.index + 1}
      </div>
    );
  }
});

var BoardSwitcher = React.createClass({
  getInitialState: function() {
    // Start off by selecting the first board
    return {
      selectedIndex: 0
    }
  },

  onToggleClick: function(evt) {
    // Here's the meat of the problem. Notice how we can use this.props here (and anywhere else in the component).
    // When this is called, React updates the state and updates the UI to reflect the new render output.
    this.setState({
      selectedIndex: (this.state.selectedIndex + 1) % this.props.numBoards
    })
  },

  render: function() {
    var boards = [];
    for (var ii = 0; ii < this.props.numBoards; ii++) {
      // We can compare to state here so we're no longer always selecting the first board.
      var isSelected = ii === this.state.selectedIndex;
      boards.push(
        <Board index={ii} selected={isSelected} key={ii} />
      );
    }
    
    return (
      <div>
        <div className="boards">{boards}</div>
        <button onClick={this.onToggleClick}>Toggle</button>
      </div>
    );
  }
});

React.render(
  <BoardSwitcher numBoards={3} />,
  document.body
);
```

## Under the Hood
* React uses concept of virtual DOM
* virtual DOM components as markers; they tell React what should be rendered
* Declarative programming style - you modify a component's state and the component tree rerenders

***

## onChange
```JavaScript
var MyInput = React.createClass({
  getInitialState: function() {
    return {
      value: "Helfewalo!"
    };
  },
  
  handleChange: function(evt) {
    this.setState({
      value: evt.target.value
    });
  },
  
  render: function() {
    return <input value={this.state.value} onChange={this.handleChange} />;
  }
});

React.render(
  <MyInput />,
  document.body
);
```
## Component Children
* children allow you to pass components as data to other components
```JavaScript
var MyDiv = React.createClass({
  render: function() {
    return <div>{this.props.children}</div>;
  }
});

React.render(
  <MyDiv>
    <span>Hello</span>
    <span>World</span>
  </MyDiv>,
  node
);
```

***

## Children
* If you look at the JSX transform, you'll find that XML children are appended as arguments to the React.createElement call. These extra arguments are passed to the component via this.props.children
```JavaScript
var ListComponent = React.createClass({
  render: function() {
    // Notice how we use the React.Children.map utility
    // here instead of working with this.props.children directly.
    // For the curious, add a debugger statement here
    // and examine this.props.
    var children = React.Children.map(
      this.props.children,
      function(child) {
        return <li>{child}</li>;
      }
    );
    return <ul>{children}</ul>;
  }
});

var middleChildren = [
  <strong key="2">Child 2</strong>,
  <a href="#" key="3">Child 3</a>
];

React.render(
  <ListComponent>
    <span>Child 1</span>
    {middleChildren}
    <em>Child 4</em>
  </ListComponent>
, document.body);
```

### shouldComponentUpdate
```JavaScript
React.createClass({
  shouldComponentUpdate: function(nextProps, nextState) {
    // You can access `this.props` and `this.state` here
    // This function should return a boolean, whether the component should re-render.
    return false;
  },

  render: function() {
    ...
  }
});
```

```JavaScript
function log(msg) {
  document.getElementById('logoutput').innerHTML += msg + "\n";
}

function superExpensiveFunction(input) {
  log('superExpensiveFunction');
  return input;
}

var MyComponent = React.createClass({
  getInitialState: function() {
    return {
      count: 0
    }
  },

  shouldComponentUpdate: function(nextProps, nextState) {
    log('shouldComponentUpdate');
    return nextState.count !== this.state.count;
  },
  
  onIncrementClick: function() {
    this.setState({
      count: this.state.count + 1
    });
  },
  
  onNoopClick: function() {
    this.setState({
      notusedstate: Math.random()
    });
  },

  render: function() {
    var output = superExpensiveFunction(this.state.count);
    return (
      <div>
        <div>Count: {output}</div>
        <div><button onClick={this.onIncrementClick}>Increment</button></div>
        <div><button onClick={this.onNoopClick}>No-op</button></div>
      </div>
    );
  }
});

React.render(
  <MyComponent number={5} />,
  document.getElementById('container')
);
```