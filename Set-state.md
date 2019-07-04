First off what is a state?

Well in simplest forms a state is anything that changes on a web page. Think of state as being thirsty versus not thirsty. your thirst is a change in state. This is similar to web pages in which a state can be if a user(or bot) hits a button or interacts with the page in some way. 

Now in order to alter the state lets say you have a constructor like: 
```
class drink extends React.Component {
  constructor(props) {
    super(props)

    state = {
      thirsty: false
    }
```
Now currently our drink class is not thirsty. Which is good but lets say you go on a nice long run and sweated a lot and now you need to replenish your electrolytes. 
Well now maybe you feel more like this:
```
if(run === true){
setState({thirsty: true})
}
```
Now this changes the state so something else occurs, so like any athlete after a run you grab your favorite sports drink. After a couple big drinks of that we can change our state back to false.
```
if(sportsDrink === true){
setState({thirsty: false})
}
```
No more thirst! With a couple quick commands you have changed your state from not thirsty to thirsty back to not being thirsty.
