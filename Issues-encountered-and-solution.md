No | Issue |Solution 
### Phase 1
 1. Issue: Display the number of edges each thread was successfully created.

    Solution: Use the Callable interface instead of Runnable. Callable call() method allows returning a result on 
    completion. 
 2. Issue: Hesitate to use between Arraylist or hashmap when creating the points to prevent duplicate points created. 

    Solution: Hashmap is used because, in searching, HashMap has an average O(1) performance for every search, so n 
    searches will be O(n). While ArrayList has an average O(n) performance for every search, so n searches will be O(n2). 
 3. Issue: Not able to kill a thread after a specific time limit.

    Solution: Using executorService timeout but the Future object will cancel the thread and not be able to get 
    information from the thread. 
 4. Issue: Encounter difficulty when merging code, some code is missing and the idea outcome is not displayed.

    Solution: Each work on a separate branch and select the branch which works the best. Then merge into the master branch.


***
### Phase 2
1. Issue: Unable to pass the user input data into the the application module.

   Solution: Implement MVC pattern so that the data input from the user in the view and pass it to the controller. The 
   controller acts on both the model and view. It controls the data flow into the model object and updates the view 
   whenever data changes. It keeps view and model separate.

2. Issue: Future not able to get the results(catch Cancellation exception) of each thread if timeout is called by the 
   executor.

   Solution: Instead of using Future object to get the results, refer to the EdgeWorker object to get the results of each 
   thread.

***
### Final phase
All previous phases issues are solved.
