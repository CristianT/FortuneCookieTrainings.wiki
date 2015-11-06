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
1<br>
The fortune cookie class opens a file and does not close it so the second time it tries to open the application fails.<br>
Typically classes provide a close method, but the dispose method is more effective.<br>

***

2<br>
Sometimes TellMeMyFortune raises an exception, if we use the dispose normally, when the exception happen we won't close the file.<br>
That is the usage of the using statement, the compiler actually converts the using into a try/finally block.<br>
[http://www.codeproject.com/Articles/6564/Understanding-the-using-statement-in-C](http://www.codeproject.com/Articles/6564/Understanding-the-using-statement-in-C)
Use it!<br>

***

3<br>
The dispose pattern as implemented in C# is used when the class contains other disposable objects, to dispose in cascade, or unmanaged resources which won't be freed by the garbage collector.<br>
- Bonus points to someone who sees that there is a missing call to _file.Dispose, either in the close function or the dispose itself.<br>
- Double bonus points to someone who sees that there is missing call to _reader.Dispose. This case is special as FxCop will report a CA2202 : Microsoft.Usage : Object 'stream' can be disposed more than once.<br>
