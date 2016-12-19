* Closure - a closure is a function having access to the parent scope, even after the **parent** function has closed;
     * Closure is about nesting functions;

> var add = (function () {
>
>     var counter = 0;
>
>     return function () {return counter += 1;}
>
> })();
>
> add();
>
> add();

> add();
>
> // the counter is now 3