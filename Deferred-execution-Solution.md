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
The function TellMyManyFortunes has a dramatic pause for each fortune found, and then it has a yield return.<br>
Yield return is used to return values to get iterators, that means that the code may not be executed exactly as seen in the function.<br>
The call to TellMyManyFortunes itself is fast.<br>
The operator Any() takes 1 second, because Any returns true if there is at least one element in the list, therefore there is no need to get the whole list.<br>
The operation Count() takes 10 seconds because it needs all the elements to count them.<br>
The foreach enumerates all the elements again, so that is 10 more seconds.<br>

***
2<br>
Adding the .ToList() to the initial call the execution of the function will happen at that moment, the operation will take its 10 seconds, but the rest of the operations will be almost instantaneous.<br>

***
3<br>
<br>
`var fortunes = fortuneTeller.TellMeMyManyFortunes().Where(s => s.EndsWith(".")).Take(2).ToList();`
<br>
bonus points for using last() in the string search:<br>
<br>
`var fortunes = fortuneTeller.TellMeMyManyFortunes().Where(s => s.Last() != '.').Take(2).ToList();<br>`
<br>
When using the foreach it is more efficient to break the loop when 2 results have already been found, otherwise we iterate the whole collection.<br>
The Where() and Take() functions are deferred and do not execute until the ToList() method is called.<br>
Deferred functions:
* Where
* Skip
* Take
* ... in general, functions that return an IEnumerable<br>
Executing functions:
* ToList
* ToArray
* Count
* Any
* ...in general functions that return a single item (bool, int, obj...), or a not ienumerable collection<br>
<br>
There is also lazy execution or deferred streaming (ForEach) and eager evaluation or deferred non-streaming (Sort, OrderBy...) where all the items of the collection have to be retrieved to give a reply.<br>
<br>
[https://msdn.microsoft.com/en-us/library/bb882641.aspx](https://msdn.microsoft.com/en-us/library/bb882641.aspx)<br>

***

4<br>
The most benefit is obtained when accessing big volumes of data or data from sources with a high return latency, but specially when chaining filters.<br>

