No | Issue |Solution 
 1. Issue: Display the number of edges each thread was successfully created.

    Solution: Use the Callable interface instead of Runnable. Callable call() method allows returning a result on 
    completion. 
 2. Issue: Hesitate to use between Arraylist or hashmap when creating the points to prevent duplicate points created. 

    Solution: Hashmap is used because, in searching, HashMap has an average O(1) performance for every search, so n 
    searches will be O(n). While ArrayList has an average O(n) performance for every search, so n searches will be O(n2). 
 3. Issue: Not able to kill a thread after a specific time limit.

    Solution: Using executorService timeout but the Future object will cancel the thread and not be able to get 
    information from the thread. 
 4. Issue: Confused about perform the lock at the method checking point or lock the points itself.

    Pending solution: Get further clarification from the lecturer. 
 5. Issue: Encounter difficulty when merging code, some code is missing and the idea outcome is not displayed.

    Solution: Each work on a separate branch and select the branch which works the best. Then merge into the master branch.