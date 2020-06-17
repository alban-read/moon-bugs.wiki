Windows is an event drive system; when a user moves a mouse; that event raises a message.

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





