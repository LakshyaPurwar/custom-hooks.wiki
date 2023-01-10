1.Custom hooks are simply javascript functions  , that are named starting with use (eg: useEffect , useState) , that can make use of 
the built in react hooks to carry out some repetitively used functionality.

2.Once the hook is created , it can be used anywhere in our code just like built in hooks, thus reducing and simpifying code.

3.We have added 2 custom hooks to learn them:

a.useConsoleLogger hook , simply wraps around the useEffect hook , to provide a specific side effect behaviour , i.e , console log the argument passed whenever it is changed.

b.useLocalStorage hook is just like the useState , but with some added functionality.It takes the first argument as a key , using which the value of the state variable returned , as by useState , is stored in the localStorage.

It works just like useState , but when the page is refreshed , it does not lose its value.
It gets initialized with the value stored in the localStorage.

4.It  makes use of useState hook , and simply wraps around it to provide its functionality .

5.It also uses useEffect , add the value to localStorage as a side effect when its updated/changed.

6.For initializing , we do not directly initialize the internal useState with the initial value passed as argument.

7.But , using the first argument key , we first check the localStorage for a previously stored value.
If present , the initializing function returns it , otherwise the default initial value.

