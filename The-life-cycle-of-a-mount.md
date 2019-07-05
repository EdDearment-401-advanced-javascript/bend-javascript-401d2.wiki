First off this article really appealed to me. The first part of the document talks about mounting which when I first read about it was confusing. One of the definitions(in the Enzyme documentation) was as follows: 
```
A method that re-mounts the component, if it is not currently mounted. 
This can be used to simulate a component 
going through an unmount/mount lifecycle.
```
This I thought was just a horrible definition because it uses the word in the definition multiple times. If you are already struggling what mounting is this definition is useless. However after reading the FreeCodeCamp version of mounting I feel like I understand it better. What mounting does is adds nodes to the DOM. This mounting is able to manipulate the DOM or render data to the DOM. The mounting process is also where a lot of the asynchronous calls to the database occur. 

The next stage in the life cycle is Updating. When a user does something on the DOM like click a button the website state should change. This causes the mounting to update. Now it doesn't always have to update say you have a trigger that only updates when a certain amount of clicks are made they DOM doesn't update until it is reached there is still some state changing, but until say 10 clicks are made nothing happens. Once those 10 clicks do happen the DOM updates thus the mounting stage updates.

The final stage at least for mounting is the un mounting stage. Simply put, the component is no longer on the DOM.

