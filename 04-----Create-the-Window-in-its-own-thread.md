### The idea is simple

We want the console running and also a window for the game graphics.

So put the window in its own thread; then start the thread.

This should leave the console still usable; and perhaps .. display the window.

Add more imports for some more windows functions.

```FORTH
library WinUser
4 import: MessageBoxA
0 import: GetModuleHandle
12 import: CreateWindowExA
1 import: RegisterClassA
0 import: GetLastError 
4 import: DefWindowProcA
4 import: GetMessageA
5 import: GetMessageA
1 import: TranslateMessage
1 import: DispatchMessage
2 import: ShowWindow
1 import: Sleep
6 import: CreateThread
1 import: UpdateWindow
1 import: PostQuitMessage
2 import: BeginPaint
2 import: EndPaint
3 import: FillRect
1 import: SetActiveWindow
1 import: GetStockObject
2 import: GetClientRect


create app-name ," MoonBugs" 0 ,
app-name 1+ value app-name

create app-title ," Moon Bugs" 0 ,
app-title 1+ value app-title
``` 

I am being over-cautious with the variables.

```FORTH
0 call GetModuleHandle value hmod  
8 cells allot
0 value win-calls
0 value hwnd 8 cells allot
0 value hdc 8 cells allot
align variable rect 8 cells allot
align variable brush 8 cells allot
align variable MSG 24 cells allot
align variable ps 24 cells allot
0 value lresult 8 cells allot

```
Expanding the event loop; and fixing some bugs..

There is no way we should have to handle WM_NCCREATE; but it gets the window created.

This is programming by experimentation.

```FORTH


4 callback: MyWndProc  ( hwnd uMsg wParam lParam )
	 
	1 +to win-calls
    
	.message
	 
	umsg@ WM_NCCREATE = IF
		discard TRUE EXIT 
	THEN
	
	umsg@  WM_CREATE = IF
		discard  0 
		EXIT 
	THEN

	umsg@ WM_DESTROY = IF
		0 PostQuitMessage
		discard 0 EXIT 
	THEN
	
	umsg@ WM_PAINT = IF
	
		." paint begin "  
	        hwnd@  ps swap call BeginPaint to hdc
	
		hwnd@ rect swap call GetClientRect drop 
		
		COLOR_WINDOWFRAME  1 +  rect hdc call FillRect drop
		
		hwnd@ ps swap call EndPaint drop
		
		." end "
		.s cr 
		discard 0 EXIT 
		
	THEN  
		
	umsg@ WM_SETCURSOR = IF
		discard 
		TRUE
		EXIT 
	THEN	
		
	umsg@ WM_NCHITTEST = IF
		." hit x y "
		lparam@ lowword .
		lparam@ hiword .
		.message
		cr
		call DefWindowProcA
		EXIT
	THEN	
			
 	." defproc " .message
	call DefWindowProcA
 
	EXIT ;
 
;
 
```
The window class and the function to make the window.

```FORTH

	
align 
create wind-class
 0 ,  
 ' MyWndProc , 	 
 0 , 			 
 0 , 			 
 hmod , 		 
 0 , 			 
 0 , 			 
 COLOR_WINDOW 1 + , 	 
 0 , 			 
 app-name , 		 
 0 ,
 0 ,
 

: register-class
	 wind-class call RegisterClassA ;


: make-window
 0 hmod 0 0  
 CW_USEDEFAULT CW_USEDEFAULT		
 CW_USEDEFAULT CW_USEDEFAULT 
 WS_OVERLAPPEDWINDOW  app-title app-name 0 call CreateWindowExA
;

```
The new poll loop; creates the window; we have to create the window on the same thread that

pumps its message queue.

```FORTH
: poll-loop   

	init-thread 
	register-class drop
	make-window to hwnd
	SW_SHOWDEFAULT hwnd call ShowWindow drop
	BEGIN
		." poll loop" cr
		10 Sleep
		BEGIN
		0 0 hwnd MSG Call GetMessageA 
		dup -1 = IF ." poll error" cr THEN
		0 >  WHILE 
			MSG call DispatchMessage drop
		REPEAT 
	AGAIN ;
```
Now the actual thread; I had to borrow the init-thread function; to ensure it is set up for FORTH.

```FORTH
hex
 
variable tid
variable thread-param

: start 
	tid 0 thread-param ['] poll-loop 0 0 call CreateThread drop ;
```

So the theory goes; you can have as many window loops as you like; if they live with their 

Windows in their own threads.


The loop pulls messages for the window on the thread; and the window proc handles them.

We get to do all the work.

Running start should display the window.

And it sort of does ... almost ..

The new thread was a success; and since I have a few threads on my desktop system; I am thinking of perhaps putting other parts of the game into threads as well.

Perhaps the sprite motion. We will see.



