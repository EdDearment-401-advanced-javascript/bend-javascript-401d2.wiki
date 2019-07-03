A brief description of all

The most basic of three is static rendering. I call this the most basic because it renders HTML to the webpage. This attribute while not having the same power as Mount or Shallow does render all the children in the DOM. This is what would be done to test a snapshot of the code.

The second level in the triad is shallow rendering. This is used when testing a component. With this you can make sure your tests are behaving as they should. This also doesn't test children of the component that is being dealt with.

The final level of the Enzyme test is mount testing. Like static rendering this method does render the children elements and needs the entire DOM. From the documentation it is a method that re-mounts a component, if it is not mounted. The ideal use for mounting is when testing full APIs and when you have components directly interacting with the DOM. 
