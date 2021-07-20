Welcome to the baliza-api wiki!

## Baliza is an application to track habits, so you can see your progress with colors.

### What can you do with Baliza?

The main objects of Baliza are routes. A route is a "path" that you want to follow, and of course a user can have as much routes as they want. Routes need to have a start date and can have or not an end date. 

A route can also have Checkpoints. A checkpoint is a "test" that helps you to know if you are achieving your goals or not. Checkpoints must have a date, that is when the chekpoint happens, and a result that mark if the checkpoint was or was not pass. Again, a route can have as much checkpoints as the user want.

Another feature of routes is the calendar. Calendar contains the days between the start of the route and the end (if there is not end date, then the calendar is at the infinitum). Days can be setted like fixed days of the week (Monday, Wednesday and Friday for example) or you can also don't mark specific days and just choose a day in the calendar and use the trackpoints in it.

Trackpoints are the smallest object in Baliza. Trackpoints are always inside a day and a day can have from 0 trackpoints to 32 trackpoints, which is the double of the houres that you should be active in a day. It has three states: red, ambar and green (like a semaphore); when red means that you failed at achieving this trackpoint, ambar that you did it but not entirely and green that you completed it perfect. By entering in the day view you will see all the unique state of every trackpoint, but when you go back to the calendar view you will see the avarege of all trackpoints state for each day.

### Using Example

Let's do an example based in a real case. Imagine you want to lose some weight, then the first thing you will do is to create a route called "loosing weight", in that route you can create some checkpoints, called "1 kg lost", "2 kg lost", "3 kg lost"... etc. At that point you can check all the days in the week as fixed days (because the normal thing is to eat everyday) and add three trackpoints per day (breakfast, lunch and dinner). 

Imagine that you eat a perfect breakfast, in that case, you will check the first trackpoint as green. However, in the lunch you eat the food you had planned but then you still hungry and you eat something more, in this case you will check the second trackpoint as amber. Finally at the dinner time you order fast food, well... for sure you will have to check the third trackpoint as red.

When you will enter in the day view you will see the three trackpoints with the colors you checked them (green, amber and red in that order) and if you go back to the calendar view you will see the avarage color for that day based on the colors of all your trackpoints checked, in this case it would be amber.

Finally, when the day you marked as the first checkpoint arrives, you will recive an email (if you marked this option) and a notification in the app, telling you that there is a checkpoint waiting to be checked. If you achieved this checkpoint (in this case, if you lost 1 kg) then you should check it with "success" but if don't then you should check it as "failed".