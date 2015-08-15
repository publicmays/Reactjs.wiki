### [Resource](buildwithreact.com)

```JavaScript
<div className="red"> Children Text </div>
<MyCounter count={3+5} />;

// here we set the scores attribute below to JavaScript object
var gameScores = {
   player1: 2,
   player2: 5
};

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