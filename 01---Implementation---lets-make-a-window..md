### Implementation 

I have waxed lyrical on the choice of computer language that being FORTH; WF32 to start.

WF32 has no words for writing a game; not even a 2D one.

We will need to make some things to get started.

First we need a display surface; the fun now begins to create a window.

## Lets make a Window

First define some imports; this list will grow as we need more and more windows functions.

```FORTH

library WinUser
4 import: MessageBoxA
0 import: GetModuleHandle
12 import: CreateWindowExA
1 import: RegisterClassA
0 import: GetLastError 
4 import: DefWindowProcA

```

The app needs a name that will be used for the windows class; and a title.
These are zero terminated not FORTH counted strings; so they have the extra zero added; and the words
once created are redefined to skip the count byte.


``` FORTH

create app-name ," MoonBugs" 0 ,
app-name 1+ value app-name

create app-title ," Moon Bugs" 0 ,
app-title 1+ value app-title

```

There is a bit of work to do to even create a window.

We need to get the module or instance handle of our running program.

```FORTH

0 call GetModuleHandle value hmod  

```

I store that in the value hmod as we need it later.

```FORTH

0 value win-calls
: test 
	1 +to win-calls ." !" 0 ;

4 callback: MyWndProc  ( hwnd uMsg wParam lParam )
	 
        test // display that we are alive..
	2 pick ( uMsg ) CASE
	
		WM_NCCREATE OF
			TRUE EXIT  
		ENDOF
		
		WM_CREATE OF
			0 EXIT 
		ENDOF
		
		WM_SHOWWINDOW OF
			0 EXIT 
		ENDOF
		
	DefWindowProcA
	
	ENDCASE
	
	0 
;
```
The nice looking case statement is full of bugs; count the dumb bugs for extra points.

win-calls is used to keep a count of windows messages; if the windows procedure is not called, due to a bug perhaps, it will be zero.

Test is a function that increments win-calls and displays an ! in astonishment when FORTH sees a message.

This will get old very soon; but at this point; it is good know that the wind-proc (almost) works.


MyWndProc is a callback function (cheers Alex for making callbacks easy!) it is the windows procedure 
which will run when the window we are creating sends any messages.

After the procedure; and its test function; I laid out the windows class structure in memory.

```FORTH
align create wind-class
 CS_HREDRAW + CS_VREDRAW ,  
 ' MyWndProc , 	 
 0 ,  0 ,  hmod , 		 
 0 ,  0 ,  COLOR_BACKGROUND , 	 
 0 , 			 
 app-name , 		 
 0 ,  0 ,
 
: register-class
	 wind-class call RegisterClassA ;

```

The key bits for the windows class are its name, its procedure and its module or instance handle.

Then I defined register-class to register it.

Next make-window is defined

``` FORTH
: make-window
 0 hmod 0 0  
 0 CW_USEDEFAULT		
 0 CW_USEDEFAULT 
 0 app-title app-name 0 call CreateWindowExA
;

register-class value class-atom
make-window value hwnd

```

So from now on we have the defined windows class; we can register the class and we can make the window.

The window will return a windows handle when it is created and that is held in hwnd.

If something is wrong it returns 0 and GetLastError could be used to see why.

Note that make-window will seem to do nothing; as no window is shown.

The very minimal windows procedure just calls test; and returns 0 to any windows message.

MyWndProc needs to grow a great deal soon.

At this point the fact that something is printed; proves that the procedure is being `called back` 
by windows.

This was the output; a great success 

```FORTH
register-class value class-atom  ok
make-window value hwnd !!! ok
```

This was a very limited success, as the window does not open yet..


 


