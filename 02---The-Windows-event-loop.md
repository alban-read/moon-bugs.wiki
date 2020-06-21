## Events and messages

Windows is an event driven system; when a user moves a mouse; that event raises a message.

Windows OS; sends messages to your windows procedure; the windows procedure is a big case statement that calls functions in your application. 
 
Windows though does not send the messages to your application; your application asks for them.

You Windows Application is a never ending loop that asks Windows if it has any messages.

```FORTH
		
: poll-loop   {: | window-handle _MSG -- :}

	register-class drop
	8 cells malloc to _MSG
	make-window to window-handle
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
```
The polling loop is quite simple; it takes messages and passes them to the window.

The event loop works on a MSG which is a structure.

Once you enter the message loop; that is all your app now runs; the console session would stop.






