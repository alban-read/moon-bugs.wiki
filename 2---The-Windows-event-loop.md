Windows is an event driven system; when a user moves a mouse; that event raises a message.

Windows OS; sends messages to your windows procedure; the windows procedure is a big case statement that calls functions in your application. 
 
Windows though does not send the messages to your application; your application asks for them.

You Windows Application is a never ending loop that asks Windows if it has any messages.

```FORTH
: poll-loop 
  BEGIN
  0 0 hwnd MSG Call GetMessageA 
  dup -1 = IF ." Error in message" drop EXIT THEN
  0 > WHILE 
   MSG call TranslateMessage drop
   MSG call DispatchMessage drop
  REPEAT ;
```
The polling loop is quite simple; it takes messages and passes them to the window.

The event loop works on a MSG which is a structure.

```FORTH
0 variable MSG 7 cells allot
```
There are a few problems
 
Once you enter the message loop; that is all your app now runs; the console session would stop.

The messages for the console and the window do get mixed in.

The windows procedure that handles the message needs to handle enough messages to the window to even operate.

This still does not display a window; and the never ending loop blocks the console anyway.


[next](https://github.com/alban-read/moon-bugs/wiki/30---Thoughts-on-FORTH)





