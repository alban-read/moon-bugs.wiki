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

create app-name ," !Moon-Bugs " 0 , 0 ,  
app-name 1+ value app-name
app-name 1+ value app-title

```

There is a bit of work to do to even create a window.

We need to get the module or instance handle of our running program.

```FORTH

0 call GetModuleHandle value hmod  

```

We need to define a windows procedure

```FORTH

4 callback: MyWndProc  {: hwnd uMsg wParam lParam | hdc _ps _rect  -- exit :}

        ." I was called by windows " cr

	uMsg CASE 
		
		WM_CREATE OF
			forth_handled EXIT
		ENDOF 
	
		WM_PAINT OF
			8 cells malloc to _ps 
			8 cells malloc to _rect 
			_ps hwnd call BeginPaint to hdc
			_rect hwnd call GetClientRect drop 
			-10 -10 _rect call InflateRect drop
			COLOR_MENUTEXT 1 +  _rect hdc call FillRect drop
			_ps hwnd call EndPaint drop
			_ps free
			_rect free
			 forth_handled EXIT
		ENDOF  
			
		
	ENDCASE


	lParam wParam uMsg hwnd cr call DefWindowProcA  
 ;

```

MyWndProc is a callback function (cheers Alex for making callbacks easy!) it is the windows procedure 
which will run when the window we are creating sends any messages.

We need to make a windows class

```FORTH
create wind-class
 0 , ' MyWndProc ,  0 ,  0 ,  hmod , 		 
 0 ,  0 , COLOR_WINDOW 1 + ,  0 ,  
 app-name , 0 , 0 ,
 
: register-class
	 wind-class call RegisterClassA ;

```

The key bits for the windows class are its name, its procedure and its module or instance handle.

Next make-window is defined

``` FORTH

: make-window
	0 hmod 0 0  
	CW_USEDEFAULT CW_USEDEFAULT		
	CW_USEDEFAULT CW_USEDEFAULT 
	WS_OVERLAPPED 
	WS_BORDER + WS_SYSMENU + WS_MINIMIZEBOX + WS_VISIBLE +
	app-title app-name 0 call CreateWindowExA 
	;

```

So from now on we have the defined windows class; we can register the class and we can make the window.

The window will return a windows handle when it is created and that is held in hwnd.

If something is wrong it returns 0 and call GetLastError could be used to see why.
Otherwise we need to keep a copy of the handle it returns

```FORTH
register-class value class-atom  ok
make-window value hwnd !!! ok
```

 
 


