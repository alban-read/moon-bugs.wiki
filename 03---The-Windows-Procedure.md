## The windows procedure has to handle every message; mainly we hope using the default windows procedure.

Less bugs not using the case statement.

Just using IF keeps it simpler.

```FORTH

4 callback: MyWndProc  ( hwnd uMsg wParam lParam )
	 
	1 +to win-calls
	0 to lresult 
	
	 ." in "  
	.s cr
	
	hwnd 0 > IF
		3 pick hwnd = not IF 
		." not my window " 
		THEN
	THEN
	cr
	
	2 pick ( uMsg )  WM_NCCREATE = IF
		4drop 
		TRUE
		EXIT 
	THEN
	
	2 pick ( uMsg )  WM_CREATE = IF
		4drop  0 
		EXIT 
	THEN

	2 pick ( uMsg ) WM_DESTROY = IF
		0 PostQuitMessage
		4drop 0 EXIT 
	THEN
	
	2 pick ( uMsg ) WM_PAINT = IF
		4drop 
		." paint begin "  
		ps hwnd call BeginPaint to hdc
	
		rect hwnd call GetClientRect drop 
		
		COLOR_WINDOWFRAME  1 +  rect hdc call FillRect drop
		
		
		ps hwnd call EndPaint drop
		0 
		." end "
		.s cr EXIT 
	THEN  
		
	2 pick ( uMsg )  WM_SETCURSOR = IF
		4drop 
		TRUE
		EXIT 
	THEN	
		
		
 
 	." defproc" .s
	call DefWindowProcA
	." -- " .s cr 
	EXIT
	
;
```
 
Its hairy enough that this is a callback; called from a background thread running its own message-pump.

Not really; it should work fine.

