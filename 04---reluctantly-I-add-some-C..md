## Reluctantly I add some C.

The goal here is to write the game in FORTH; which also brings in assembler.

Reluctantly I also wrote some C; the reason is that something puzzling in the windows procedure call back was breaking; and I after being puzzled for a good percentage of total time spent on project so far; I decided to work around the problem.

I have add a small C DLL that fixes the callback related problem.

You may recall that there are three parts to making a window; these are windows creation; the windows procedure and the message pump that sends the windows messages.

Something I think in the windows procedure was the issue; to get the window running correctly; I have added a function make_window in C; that creates the windows; creates a windows procedure; and then forwards the messages on to the FORTH call back to do the work.

This works ok; and can be changed later; if I figure out what the actual problem was.

The C code creates the window and one of the arguments is the FORTH callback.

In FORTH we add the DLL and use the one function it provides.

```FORTH 

library WINSHIM.dll
5 import: make_window

...

400 600 10 10 ['] MyWndProc make_window to hwnd

```

The C side gets the message and passes it along.

```C
// FORTH call back
	WNDPROC call_forth = nullptr;

	LRESULT CALLBACK MainWndProc(
		HWND hwnd,        // handle to window
		UINT uMsg,        // message identifier
		WPARAM wParam,    // first message parameter
		LPARAM lParam)    // second message parameter
	{
		int forth_response = call_forth(hwnd, uMsg, wParam, lParam);
		if (forth_response == 4444) {
			return 0; // handled by FORTH
		}
		return DefWindowProc(hwnd, uMsg, wParam, lParam);
	}


```
And the FORTH does this 

```FORTH
4 callback: MyWndProc  ( hwnd uMsg wParam lParam )
	 
	1 +to win-calls
    
	.message
	
	umsg@ WM_PAINT = IF
		." paint" cr
		hwnd@ ps swap call BeginPaint to hdc
		hwnd@ rect swap call GetClientRect drop 
		-10 -10 rect call InflateRect drop
		COLOR_MENUTEXT 1 +  rect hdc call FillRect drop
		hwnd@ ps swap call EndPaint drop
		return_handled
	THEN  
		
	umsg@ WM_NCHITTEST = IF
		." x y " 
		lparam@ lowword .
		lparam@ hiword .
		cr
		windows_default
	THEN	
				
	umsg@ WM_KEYDOWN = IF
		wparam@ VK_LEFT = IF
			." left"
		THEN
		wparam@ VK_RIGHT = IF
			." right"
		THEN
		wparam@ VK_SPACE = IF
			.message
			." fire"
		THEN
		wparam@ VK_ESCAPE = IF
			hwnd@ CloseWindow drop
			return_handled
		THEN
	THEN	
 			
	0 ;

```

FORTH still executes the thread; runs the message loop; and responds to all the messages.

Every message we do not intercept is fed back to Windows in the C DLL.

We have two return patterns; we return_handled; if we took care of the whole message.

We return windows_default if we want windows to also handle the message after us.

```FORTH

: return_handled  \ FORTH handled it
  discard 4444 
  postpone unnest  ; inline
  
: windows_default \ windows can handle
  discard 0
  postpone unnest  ; inline	
	
```







