### The idea is simple

We want the console running and also a window for the game graphics.

So put the window in its own thread; then start the thread.

Forth has some work to do to set up a thread; allocate its stacks; set up user variables and so on.

WF32 provides init-thread which I borrow for that; a straight Windows thread without it will crash.

```FORTH

variable tid
variable thread-param
	
: poll-loop   {: | window-handle _MSG -- :}

	." message loop " cr
	register-class drop
	8 cells malloc to _MSG
	make-window to window-handle
	." handle: "  window-handle . cr
	app-name window-handle SetWindowTextA drop
	SW_SHOW window-handle ShowWindow 

	BEGIN
		BEGIN
		0 0 window-handle _MSG Call GetMessageA 
		dup -1 = IF ." poll error!" cr THEN
		0 > WHILE 
			_MSG call DispatchMessage drop
		REPEAT 
	AGAIN ;
	
	
: poll-loop-thread   
	init-thread 
	100 Sleep
	poll-loop   
;

: start 
	tid 0 thread-param ['] poll-loop-thread  
	0 0 call CreateThread drop ;

``` 

So the theory goes; you can have as many windows message loops as you like, 
if each loop has its own thread. 

The message loop pulls messages for the windows on its thread; and the window procedure then handles them.

Running start should display the window.
 


