This is the solution to the proposed exercise, if you want to learn something from the exercise do not read it before doing it.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
If you want to see the solution scroll down.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
This lines are here to prevent you from accidentally seen the solution.
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
1
* Create a builder method to throw the exception
* Throw an ArgumentNullException. Throw always the most specific exception possible.
* Bonus point to anyone who sees that PickRandom needs a check to be not empty or the Single function will fail.

***

2
* Custom exceptions name should end with 'Exception' and inherit from Exception, have an empty constructor, one with a message and one with a message and an inner exception, all constructors should call the base constructor.
* AppDomain.CurrentDomain.UnhandledException is the last line of defense when a exception happens, but it cannot prevent from the exception to continue being propagated.
* Sometimes the function TellMeMyFortune cannot perform the operation it was designed for, that is why there is an exception.
* Catch a BadLuckException in the main function and inform the user, continue the execution or repeat the question, as preferred.
* It is discouraged to catch the exception in FortuneCookie.TellMeMyFortune, always catch in the outter escope possible.
* Catch BadLuckException, not Exception, always catch the most specific exception.

***

3
* Adding fortuneTeller.WillIMarryARichPerson() will throw a StackOverflowException, there is no way of recovering from that, the only way to void it is to fix the code.
* A return false in the function will do.
* The point is, it might be justified to put a try catch over the whole main function to finish gracefully, but even then some exceptions might put the application in a really unstable situation.

***

4
* An empty name passed to the class FortuneCookie throws an ArgumentException, the main function should check for the string length and ask again to the user. 
* Avoid using exceptions as part of the code flow, in this case avoid catching the exception in order to show the message and asking again. 
* ArgumentException is a development exception, it is there for the developer to see and fix the program. 
* Bonus points to anyone who sees that the exception thrown by FortuneCookie should be an ArgumentNullException if the parameter is null, always throw the most specific exception, there is no need to be always that meticulous but it can help better troubleshoot problems during development. 
* There was actually a failing test to help finding it out.
* Using a checker for such situations might be a good idea, see CheckExtensions.

