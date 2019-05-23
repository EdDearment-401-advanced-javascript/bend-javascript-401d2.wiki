Javascripts Async behavior is because of the nature of the web (request, response). This came to Node.

This behavior allows us to run functions simultaneous. This is un like other languages which runs a function and then completes it then moves on to the next function. Javascript can also act this way as well.

You should NOT make synchronous AJAX requests.This is because of the nature of the web it locks up user interaction. 

I heard to think about it like a waiter in a restaurant. A waiter can take an order bring the order to the cook then wait on another table. (This is asynchronous behavior). However, if the waiter was synchronous the waiter would take your order then bring it to the chef then not do anything until your food is finished. Compared to the first situation this would be really inefficient especially on the web.