### FlowChart of the program 
![Flowchart of the program](https://lh3.googleusercontent.com/l66WKcCQBK0zJqeeVauEu50s2RPfj-qGCKw59mY1SlglPUlRxml08-2Que5NI12LHnw6gR0OMLgRfr7uHbIOWbm-3mRE8BgQLGujy6Q4Ge3Mbs_wXLZ6qL7Gfr0mgjA9oJE-o3B5ZQ-cRUgr9vaJEm0QJYgA20s4vp-vfxQybceRXxVTpAEFofK8ufm2ZJQSBlcRf1a2ZUCBF7rj1aIcoyYmXN4IWECOL7S5G44NLjVbjGhj98hIf5FYJ6jpPsh3G6iaCUT3k-qrPFyfCXoYZZxRq97IYpY9rV5I3V_ZqKjRw71Cka8TjrwKCTCPdQb8HC_B19yG4t6HQpsHnvC3krKnz6De37B7b1ZSS_9wA21lsaEwUSO97dge9BqYcFLys_S_2LWdjwyqusLghwA8teDw0Icd8NNnTl9sTaHxG-cQW-3eV_wZb_zFnscXqKoimvovM2IZkhgqpi0ATu-OwBRvJfU16LboKkKzYeiYQ5A2-TWajYKcIrc6KlU5c_oWVY_nQMgATi6vHBVavX51AJ0JUuSaqQq_oPqUMYN3Bk8AZxEG8K2t9HTGRHDJjHDPQaOchhrn96Ruo_QOqbNMWZ9-puY_QZyValiRmkMGZiTZ93K6WxvlO4FKpReik62kCXcmRbkNky-E8h0R2QhfKrPSkuok78C_amgQrJq3QYa2aE0dC5tDfS7WmY0z=w508-h954-no?authuser=0)

### Pseudocode
MapAccess Class

class MapAccess

declare Hashmap object called pairPoint
declare Map object called map
declare and assign isRunning with true
declare and assign isInterrupted with false
 
function generateDifferentNumber (integer size)
set random1 to a random integer
set random2 to a random integer
           	while (random1 equals random2) 
           	reassign random value to random2
assign random1 and random2 to an integer array randomNo
return randomNo
 
function boolean createEdge () 
synchronization the block with pairPoint object 
if not interrupted 
declare and assign randomNo with function generateDifferentNumber
declare and assign point1 with first index of randomNo
declare and assign point2 with second index of randomNo

declare and assign i with 0
while pairPoint contains point 1 OR point 2 AND i < 20 
reassign new value to randomNo  
           	reassign new values to point1 and point2
increment i with 1
           	if i == 20 OR isRunning is false 
           	print “No Matched Point, cannot form edge”
           	print “Failed to form a single edge after 20 attemps”
           	set isRunning false
           	return false
endif
If isRunning is false 
print “One of the threads failed to form a single edge after 20 attemps”
           	return false
endif
print pairPoint
return true
else 
           	return false
endif
 

run method 
           	while isRunning is true
           	           	try
                                  	sleep the Thread for 100ms
                 	catch Exception 
                 		Interrupt current thread
                                  	set isInterrupt true
                     		print “ thread was interrupted, failed to complete operation ”
Call function createEdge()


MapWorker Class
class MapWorker implements Callable <Map>

declare MapAccess object called mapAccess
 
call method 
           	while (MapAccess is running AND MapAccess is not interrupted) 
                      	try 
                        	sleep the thread for 100ms
catch Exception 
           	print “ Thread was interrupted. Timeout ”
           	set MapAccess to Interrupted
           	return pairPoint from mapAccess
call function createEdge from mapAccess
return pairPoint from mapAccess

Main Class

main method

           	declare HashMap object called map
           	READ(NUMBER_OF_POINTS) as n
           	READ(NUMBER_OF_THREADS) as t
           	READ(PROGRAM_RUN_TIME) as m
 
           	declare ExecutorService with threadpool of t
           	declare a Callable set called callables
 
           	for i to t with i = 0
                          	create callable MapWorker object
                          	add the callable object into callables set
                          	increment i with 1
           	
           	invoke all the callable object in the callables set and store the output into a Future list, 
	timeout after m seconds

           	for each item in Future list
                          	print future object
           	
           	shutdown the ExecutorService
 
function generateRandomPoint ()

           	double x = random double
           	double y = random double
           	return new Point(x,y)
 
function generateUniquePoint (int n)
           	declare HashMap object called map

           	for i to n with i = 0
                       	declare and assign Point object called point with function generateRandomPoint
           	           	while map contain point value
             
