## My opinionated FORTH thoughts

**FORTH is wonderfully simple.**

FORTH is what happens when someone brilliant thinks up original ways to solve problems by throwing conventional wisdom and the current state of the art; straight out of the window into the car park three floors below.

Although those were different, simpler times; the state of software over-complexity is probably far worse now.

The purpose of any programming language is to assist; support and enable a person to more easily instruct a computer.
The person wants to solve a problem (e.g. write a game; perform a calculation; process some data, control a telescope etc.) 

A computer needs to be told exactly what to do; it only understands extremely simple and tedious to express instructions.
So a high level language tries to map the ideas of a human down to the level of the processor.

FORTH is relatively successful at this; the person gets to build a high level human readable description of the problem. 
By defining new words out of the small building blocks that the computer can execute.

FORTH as a language (and sometimes operating system) provides a small responsive, interactive 
(yet often unsafe and super dangerous) coding environment. 
Since it is interactive; it can be very productive.

**Perhaps we can understand FORTH better if we use it to actually write an application.**

First some more thoughts.

## FORTH online community - best avoided.

The online FORTH community (if it can be described as one); is a strange and toxic mix 
of highly astute professionals; commercial business people who sell niche embedded systems products; 
skilled language creators; amateur enthusiasts; and infuriating trolls with very severe mental health issues.

Suspiciously few people discuss the great apps they have written in FORTH.

Rather like LISP; FORTH attracts some extreme fanatics that believe their mastery of the language places them into a uniquely powerful and superior class to all others.  

I believe is possible to like and enjoy FORTH while not getting all stuck up about it.

All public FORTH newsgroups and online forums are best avoided due to the chronic troll infestation.

If this seems like a harsh criticism; go ahead and take a look at any FORTH online user group.


## Conformance of a system designed by non-conformists

Many FORTH systems attempt to satisfy ANS standards; while usually providing many more functions.

It still seems that many very useful (even essential) common words that you really need; are not present in the standard; and not consistent across implementations.
 
The standard is still useful.

### The FORTH trap

One trap for choosing FORTH to develop an application is that it is tempting to endlessly extend and re-invent FORTH 
instead of actually writing any applications using it. 

Writing an application does involve extending FORTH with new words that do become just like part of the new system.

FORTH is very extensible; It is possible to add new structures; new control flow; object oriented systems; expert systems etc can be added to it.

This level of extensibility allows for the definition of new domain specific languages.

It is also possible to regard FORTH as just a nice standard library of useful functions.

This was especially useful on smaller micros back when the computers didn't even know how to divide two numbers.


### Single threaded

FORTH is usually single threaded; the FORTH dictionary contains a great deal of mutable global state.

Even so FORTH is well able to support cooperative multi-tasking by switching contexts only at safe points; this 
has been used both for background tasks and interactive time sharing where each user has their own set of user variables.

Twenty or thirty years ago; this was quite useful; when time-sharing was more in vogue; 
and the average system was less powerful than a modern wrist watch.

None the less FORTH is not a great match for modern multi-core systems; since it is very likely to use only one core.



### The FORTH dictionary 

Is not like a Python etc Dictionary.

FORTH functions/procedures/literals/variables/constants (everything) are stored by name in a big global list called the dictionary; functions are called words in the dictionary.

The FORTH dictionary is like a list that always grows; it can only be shrunk by deleting the latest word at the top; back to some previous point.

It is not recycled; compacted; garbage collected or in any sense at all, dynamic.

If you define a word; you can redefine a new copy of it later in time; and later in the dictionary.

The original word continues to work; and to be referenced by all earlier words.

Only later words will use your new word.

This is deliberate.

The Dictionary is not sorted; FORTH generally just brutally searches it.

This can still be reasonably fast as the Dictionary can be split into N lists; based on for example the length of a word.

Also the dictionary is split into vocabularies; an example would be the assembler has its own vocabulary; this stops the users view being hopelessly cluttered with internal words; and also allows the names of words to be defined as appropriate.

The user chooses the search order; and in which vocabulary new words are being created.

The Dictionary contains global definitions.

In memory the Dictionary grows up; it is normal for the parameter stack to grow down towards it.

For temporary and dynamic allocations; that last for the duration of a word; you can use some scratch space at the end of the dictionary; in the empty space between the end of the dictionary and the parameter stack.

This is especially useful for string manipulation; FORTH is not, by the way; my first choice for text processing.

### The FORTH stacks

To execute any words you can just type them in as commands into the console.

FORTH words take values off an explicit parameter stack and return values to that same stack.

You could perform impressive feats of functional programming with FORTH words as they can be written with no side effects 
other than performing a function that transforms the stack.  

The FORTH kernel is full of words that work exactly like that.

FORTH words for this reason are also very easy to test.

FORTH words should be re-entrant; not reliant on anything beyond the stack for input.


### Global and Local

It is possible (and tempting) to use lots of global variables defined in the dictionary.

LOCAL variables (that last for the duration of a word) are also available if necessary.
If you do use LOCALS; you are creating stack allocated variables just like C etc.
 
Surely you should be writing a lot of smaller, more understandable words instead.

True HEAP allocation is available also; either using the operating system memory allocations; or rolling your own heap.

You can even have a garbage collected heap; you just need to implement it entirely yourself from scratch.


**FORTH Interaction**

The FORTH outer interpreter (console) is very simple; you provide any arguments needed to a word by entering them
 first on the command line.

So to test if 3 plus 4 is still 7; the following phrase is used.

```FORTH
3 4 + .
=>7 ok
```

Which should return 7 to the console.

### FORTH is not safe

The FORTH interpreter is great at recognising things that are not words; and pushing them onto the parameter stack.

The data or parameter stack is a stack of fixed size memory cells.
The parameter stack has no clue what is pushed onto it; other than each item is a certain length (32 bits perhaps.)

If you want to add 7 to the letter A you can do that.

```FORTH
char A 7 + emit
=>H ok
```

Not because FORTH knows what it is doing; FORTH assumes that you know.

Literally you are just adding 7 to 65; the point is; it _is up to you_ to track what you leave on the stack.

If you want to push an address onto the parameter stack and then run it; just go for it.

```FORTH
' .time  ok[1]
.s [1] 4265509  ok[1]
execute 15:31:18 ok
```
We took the address of .time (which displays the time.) and left it on the parameter stack.

Then we just ran it.

Execute took a number off the data stack; and called it.

Lets not even get into fiddling with the return stack; which you can also freely do.

### FORTH words

FORTH words; are composed either of data, of lists of other FORTH words; or of assembly language or machine code definitions.

```FORTH
words
---------- forth -------------------------------------------------------------------------------------------------------environment?       environment       (+to2!)           (to2!)            2value            2constant
2variable          ls                dir               cmd               editfile          edit
shell              exec-cmd-wait     exec-cmd          exec-process      words             with-address
.constants         word              pocket            sort              quick             bsearch
cstr-descend       cstr-ascend       cstr-compare      precedes          anew              possibly
marker             mark              do-marker         restore-search-order                (restore-search-order)
save-search-order  save-marking-info                   get-marking-info  (forget)          vtrim
trim-winlibs       trim-chains       full-trim         trim?             sys-trim?         (sys-trim?)
in-space?          fence             >forget-extra     >pre-user ...
```
Those were some words from the dictionary.

### What are FORTH words?

Contrary to the freely typed parameter stack; FORTH words are strongly typed.

The first element in the words list; can be regarded as the pointer to the words class; that governs its behaviour.

For example some words are variables; some are constants; some are high level procedure definitions and some are low level code.

I will show you a global variable.

```FORTH
variable user-name 256 allot
```
A variable called user-name is created in the dictionary with 256 bytes of storage.

We can place a string value into the variable.

```FORTH
s" Alban Read" user-name place  ok
```

If we de-compile the word with see; we can see it is a variable class word (DOVAR)

```FORTH
see user-name
variable user-name  
\ user-name is defined in (console)
\ ' (comp-cons) compiled
\ code=$41C060 len=10 type=146
mov     ecx $804FEC                        
jmp     ' dovar                          
```

When we type user-name it runs its class DOVAR that returns its own address.
e.g.
```FORTH
user-name  ok[1]
. 8409068  ok
```

In this version of FORTH; the address where the words data begins; is being passed to DOVAR in ecx.

That was a lot of behind the scenes detail.

You can just use the variable like so.

```FORTH
user-name count type 
=>Alban Read ok
s" - is bored of writing notes." user-name +place  ok
user-name count type 
=>Alban Read- is bored of writing notes. ok
```

The word ``` variable ``` builds variables; the word ``` : ``` compiles new words from text; the word  ``` code ``` builds new code words etc.

In FORTH you can define your own new types of words; and then create instances of them with words like variable; which is a word building word.


###  FORTH as an assembler 

FORTH normally includes an assembler; which allows you to write code words; without entering hex digits.

FORTH assemblers include machine instructions; and also FORTH-like control flow constructs; which are best described as very weird.

Naturally FORTH is a very powerful extendable Macro-Assembler; the entire language is available when assembling code.
It surprises me that we don't see assemblers packaged inside and driven by a general purpose interpreter more often. 

FORTH assemblers are often implemented with very non-standard back to front syntax; but this is not necessary; and does not seem useful.

Many FORTH implementations do have an assembler that somewhat resembles standard vendor assembly syntax.
None the less they are not standard; and they are often not well documented.

Thanks to the strange assemblers; two FORTH systems for the same processor are not often very compatible with each other.

All the code words follow the same universal calling convention; a running word takes values from the stack; loads them into machine registers; performs any operations; and places the results back on the stack.

FORTH is a great assembler; as it allows you to write lots of small code words; test them individually; and then
combine them together into larger words; under the supervision of the FORTH inner interpreter.

Consider that within a code word; you have your arguments on the stack; that you can fetch; you can return your results on the stack.

And you have a set of local variables (the scratch machine registers) you can use for temporary values and computation.
It is easier than writing assembler code in most other places.


In general functions in FORTH are very small; and very widely reused; which is good.


### FORTH Performance

This is interesting; there are normally two interpreters in FORTH; and a compiler.

There is the outer interpreter that takes in text from a file; or from a console; and either executes it; 
or compiles it into new words.

This `outer interpreter` is reasonably quick for something handling text; as the FORTH syntax is so simple.
The compiler in FORTH is also typically very simple; which means that compilation is also very fast.
So working in a FORTH console session; feels very responsive; even on slow systems. 
(There is not that Julia-Pause while LLVM runs for a minute every time you enter a new function.)

There is conceptually (and often in reality) a second inner interpreter; that `runs` the compiled words.

A FORTH compiled word must contain at least some literal (immediate) data; and the addresses of a list of other words to call.

In some execution models high level words are nothing but list of addresses; and some literal data.
This is very nice; as you can convert them back to FORTH; and analyse them etc.

The inner interpreter threads its way through the addresses; calling them in turn; at some point reaching a word that is code; which it has the processor jump to; the code words are executed by the actual processor.

The inner interpreter and associated code words are creating a virtual machine that understands how to execute FORTH.


There are several common ways of arranging the inner interpreter (4 common ones); there are great discussions and diagrams online. 

In general:-

For every step; the interpreter looks up the address of the next word; looks up the execution address of that word, 
then executes it; and for high level words; what is executed is essentially the equivalent of a sub routine call instruction.
 
In between following pointers simulating the subroutine call return stack; and simulating branches; some actual code words run that do real work.
These code words run at full CPU speed; and then return again to the FORTH interpreter.

This method of interpretation is actually fast; the interpreter is very simple; uses few instructions; and executes very quickly.

By very few instructions :-

```FORTH
	ldr pc, [ ip ], # 4
```

Other interpreted languages often either work just on the program text; or they compile code to some special byte code format; and interpret the token codes using some kind of giant switch statement.
That is slower and more complicated than threaded code.

To make that fast; all you need to do is hire a team of experts; and have them spend a decade writing an interpreter very carefully; and writing a JIT that converts the byte codes to machine code on the fly.
This is the mainstream approach.

In FORTH some words know to do something at compile time;  these immediate or compile-time words run code while a new word is being compiled.

These include words like IF; that will compile in the necessary test and branch data.

### Extensive use of code words

Often in FORTH many of the words in the dictionary are implemented as code words in assembly language.

Even ones that could be quite reasonably written in FORTH.

In theory; very few words need to be written in assembler.

Code words are needed to do maths or low level input/output, to provide an interface to the operating system.

The lack of FORTH source code in FORTH systems; really contributes to a lack of portability.

This frequent use of code words; does make a FORTH system faster; in essence you are actually running hand written assembler from the FORTH kernel under your own code.

When you are writing a code word; you typically have some scratch registers available that you can use as local variables within that word; it can seem easier to handle the parameter stack from assembler.

If this seems to be the case; the choices are to use LOCAL variables and or to create smaller less complex words.

The suspicion that words in FORTH may be code words because it is easier to write them that way is not a great advert for the language.

Any large program is full of function calls.

The function call overhead of FORTH (thanks to the simple way the stack is used) is very low compared 
to other high level languages again making it feel faster.

However; since the compiler in FORTH is often simple; FORTH is not likely to win prizes for raw execution speed.

Mixing code and date has negative performance impacts on caches.
It is probably worth splitting the code in the dictionary from the data in the dictionary.


### The FORTH compiler.

The FORTH compiler varies by implementation and goes all the way from very simple to fully optimising.

The nice thing about the simple compilers is that they are easy to understand.

The simplest FORTH compiler; compiles words from text into a series of addresses that the inner interpreter threads its way through.
This results in the processor jumping to a series of addresses under the direction of the inner interpreter.
 
It is possible for some compilers to create words that are composed out of directly executable call or jump instructions instead.

In this case the high level words; are not lists of addresses; they are machine code that is full of call or jump
instructions to the lower level code words.

This is subroutine threading; it is a weak form of compilation; and not always faster than a direct threading inner interpreter.

### Optimising compilers

It is possible for a FORTH implementation to start with the indirectly threaded approach; then add some words to optimize a high level word into a subroutine threaded code word.

Think of this as converting high level words; to very badly written code words; using the compiler.

The next optimisation after this is in-lining; rather than calling all these tiny functions; the compiler includes their code in the new word.

Again you could do this by hand; look at the code in each word you are using; and copy it to your new code word.

In-lining by itself; can significantly speed code up; but if you did this manually you would notice that the code was stupidly redundant.

Simply in-lining; creates a lot of redundant and inefficient instructions; and it is useful for the compiler to optimise the code.

The following examples are from WF32 a very nice FORTH for windows; that I happen to use.

You want the compiler to recognise that constants do not always need to be pushed onto the stack; or moved into a register; but can be 
used in instructions directly.

You do not want ``` 4 * .``` to be compiled as  :- 
```FORTH
imul    eax eax $4                    
jmp     ' .                            
ret                                        
```
You want the compiler to notice this can be optimised and do this :-
```FORTH
shl     eax $2                         
jmp     ' .                             
ret                                
```
There is no limit on potential compiler sophistication; all the usual optimisations can be applied if the compiler is smart enough.

In WF32 the logic for optimising power of 2 multiplications is here :-

```FORTH
: imul-immed ( n )
    dup -1 = if postpone negate drop exit then
    dup 0= if mov-immed exit then
    dup 1 = if drop exit then
    dup 2 = if postpone 2* drop exit then
    dup count-bits 1 = if
      msbit shl-immed exit    \ shift for 4 8 16 32 etc
    then
    >r asm[ imul eax eax r> a;]
    ;
```
It is readable; if the user tries ```  2 * ``` it is recognised as equivalent to the single code word ``` 2* ``` which does an add; and that is compiled instead.

``` 2*  ``` is a common word defined here as an add (eax holds the top of stack):-

```FORTH
code 2*         ( n1 -- n2 ) \ multiply n1 by two
    1 1 in/out
      add     eax eax
      next; inline
```	  
In a non-optimised FORTH to get the benefit of ``` 2*  ``` the user needs to be explicit about typing in  ```  2*  ``` 
In fact this is normal behaviour for FORTH users.

With the in-liner working the  ```  2*  ```  code word would be included in the new word; and work correctly as an add.

With the optimiser logic here; typing ``` 2 * ``` will cause also cause the ``` 2* ```` word to be used.

Even better there is general logic for 4,8.. to generate shifts; meaning we have no desire to define 4*, 8*, 16* .. as words.

For 3 or 5 times; the general slower case of imul would be used.

If we felt a deep need to accelerate ``` * 3 ``` and ``` * 5 ``` or other cases in code we could also define these in assembler as:-

```FORTH
code 3*         ( n1 -- n2 ) \ multiply n1 by three
    1 1 in/out
      lea     eax dword { eax eax *2 }
      next; inline

code 5*         ( n1 -- n2 ) \ multiply n1 by five
    1 1 in/out
      lea     eax dword { eax eax *4 }
      next; inline
```
Now we have implemented some efficient INTEL ways of multiplying by three and five; and better still we can add them now to the compilers list of things to check.

```FORTH
: imul-immed ( n )
    dup -1 = if postpone negate drop exit then
    dup 0= if mov-immed exit then
    dup 1 = if drop exit then
    dup 2 = if postpone 2* drop exit then
	dup 3 = if postpone 3* drop exit then
	dup 5 = if postpone 5* drop exit then
    dup count-bits 1 = if
      msbit shl-immed exit    \ shift for 4 8 16 32 etc
    then
    >r asm[ imul eax eax r> a;]
    ;
```
From now on we pick up on any multiplications by 3 or 5 and optimise them.

We could define 10* as 
```FORTH
: 10* 2* 5* ;
```
and see the satisfying  results :-
```FORTH 
 add     eax eax                         
 lea     eax dword { eax eax *4 }       
```
The same logic is not used to replace division with shifts.

shifts are not equivalent to division for signed numbers; the behaviour is different.
 
If you use ``` 2/ ``` you are expected to understand it is not equivalent to ``` 2 / ``` in all cases.

See shift considered harmful. 

https://apps.dtic.mil/dtic/tr/fulltext/u2/a031883.pdf


It is probably an issue for a FORTH compiler that the functions are so small; it makes optimisation harder of the whole program.

The state of the art in C compilers; is in general way more advanced than the compiler in a typical FORTH system.

The end result is that the C compiled code; will generally be faster than the FORTH code; complexity wins in the end.

Most available open source free FORTH systems use a lot of assembler; reflecting a pragmatic and realistic lack of confidence in their compilers. 

Nothing stops anyone writing a conventional recursive descent compiler for FORTH; it just sort of misses the whole point.


### Avoid diversions

That was an example of how much fun we can have just pointlessly messing around with FORTH, beware of that.

That was all time spent ' not writing an application '.


### Open Source FORTH

There are a number of nice well written open source FORTH systems.

You just want to avoid all the toy ones; FORTH is like LISP in that it is easy to implement at the surface toy level,
 and rather harder to implement in any real depth.

The heyday of FORTH was probably back when FIG were printing listings that you could type in with a hex editor; patch up; and get your Z80 or 6502 to run something better than **BASIC**.  I seem to remember Forth 83 being nice.

FPC was also very nice on DOS systems; and Win32Forth had a good run on Windows.

These days it is hard to safely run Forth on Windows due to A/V heuristics churning out false positives.

The anti-malware AIs assume self modifying software that only one user has ever downloaded in the last year; must be a novel new virus.

I presently use WF32 on Windows; and !WimpForth on RISCOS.

Both of these FORTHS were inspired by Win32Forth.

RISCOS is a micro-computer OS; and FORTH feels more natural there.

Although on Windows WF32 seems fast and nicely thought out.
 
**Commercial FORTHS**

It is hard to understand how there is even a viable market for commercial FORTH on the desktop at all.
I suspect there are a few key industrial military complex customers that keep the few FORTH businesses ticking over.
Even if true; I would have assumed the revenue would have come from support rather than selling compilers.
None the less commercial types do sell compilers; I am just not their target audience; although curiosity drove me to purchase one or two just to see if they were really awesome or not. 
 

**Hosted FORTH**

FORTHS can run on bare metal; I tend to run them on another operating system; for convenience.

This does create an internal contradiction; running something simple fast and light; on top of `a giant pile of bloated over-engineered bug ridden garbage` that is our conventional 21st century operating system.

There are clearly lighter distributions of Linux; and Haiku might be nice to try one day.

I typically just `suffer the windows malaise` because suffering makes us stronger; and I need to control the lights on the fans on my PC.

I also use RISCOS which feels more natural with FORTH; I don't suggest this is necessary.

FORTH is part of a larger family of languages; which include postscript, Factor, and possibly some others.



The picture below shows WF32 an interpreter and native code compiler running in Windows Terminal; finally a decent terminal. 

We can see that WF32 has allocated one megabyte of memory; meanwhile the Windows Terminal is using nearly 30MB.


![Windows Terminal running Wf32](https://github.com/alban-read/moon-bugs/blob/master/wiki-assets/forthmem.PNG)














































 

















