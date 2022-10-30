# home

* [Test Spec](#Test-Spec)
* [Test Plan](#Test-Plan)

### Test-Spec
1. **Performance Test** <br>
This test sets the best possible performance expectation under a given configuration of infrastructure. <br>
It also highlights early in the testing process if any changes need to be made before the application goes into production.

2. **Load Test** <br>
This test is basically used for testing the system under the top load it was designed to operate under.

3. **Stress Test** <br> This test is an attempt to break the system by overwhelming its resources.

[home](#home)
### Test-Plan

1. **Test Plan node** <br> is where the real test plan is kept.

2. **Workbench node** <br> It simply provides a place to temporarily store test elements while not in use, <br>
   for copy/paste purposes. When you save your test plan, Workbench items are not saved with it.

3. **Thread Group**<br>
Thread Group elements are the beginning points of your test plan. As the name suggests, <br>
the thread group elements control the number of threads JMeter will use during the test.<br> 
We can also control the following via the Thread Group :
   - Setting the number of threads
   - Setting the ramp-up time
   - Setting the number of test iterations


