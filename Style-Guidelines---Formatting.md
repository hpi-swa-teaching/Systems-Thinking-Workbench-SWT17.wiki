###  [Potato Formatting](#format)

- [Inline Message Pattern](#inline)
- [Type Suggesting Parameter Name](#type)
- [Indented Control Flow](#flow)
- [Block as parameter](#blockparam)
- [Rectangular Block](#rectang)
- [Guard Clause](#guard)
- [Conditional Expression](#cond)
- [Simple Enumeration Parameter](#enumParam)
- [Cascade](#cascade)
- [Yourself](#yourself)
- [Interesting Return Value](#return)
- [Method Template](#methodTemplate)
- [Full Stop Symbol at the End](#fullstop)
- [Blocks](#blocks)

## <a name="format" /> Formatting

### <a name="inline" /> Inline Message Pattern
In **VERY LONG** methods write messages without explicit line breaks.  
Do this:
```smalltalk
	from: fromInteger
	to: toInteger
	with: aCollection
	startingAt: startInteger
```
instead of this:
```smalltalk
	from: fromInteger to: toInteger with: aCollection startingAt: startInteger
```
### <a name="type" /> Type Suggesting Parameter Name
Start parameter names with 'a' or 'an' followed by their most general expected class.
If there is more than one parameter with the same expected class, precede the class with a **descriptive** word.
```smalltalk
	at: anInteger put: anObject
	at: keyObject put: valueObject
```
NO ` anotherObject` !!!

### <a name="flow" /> Indented Control Flow
Do not break down messages with zero or one arguments.
```smalltalk
	a < b ifTrue: [...].
```
For messages with two or more keywords put each key word/argument pair on its own line, indented one tab. 
```smalltalk
	a < b
		ifTrue: [...]
		ifFalse: [...].
```

### <a name="blockparam" /> Block as parameter
If a method has a single parameter and that parameter is a block and the object the method is invoked one is the result of a simple expression, leave the call is the same line as the simple expression.

A simple expression is either:
1. self
2. a directly accessed instance variable
3. A method call without parameters on 1 or 2.

Example:

```smalltalk
self segment ifNotNil: [^ self].

self potato segment
    ifNotNil: [^ self].
```

### <a name="rectang" /> Rectangular Block
Make blocks rectangular with square brackets as upper left and bottom right corners.
If statement is simple fit on one line:
```smalltalk
	ifTrue: [self recomputeAngle].
```
If the block receives parameters, leave the parameter declaration in the line of the method.
If this block consists of only one statement, leave the statement in the same line.

```smalltalk
    do: [:n | self recomputeAngle].
    do: [:n |
        self reset.
        self recomputeAngle.].
```

If statement is compund, bring block onto its own line and indent like:
```samalltalk
	ifTrue:
		[self 
			clearCaches;
			recomputeAngle].
```

### <a name="guard" /> Guard Clause
For formatting code that should not execute if a condition holds
---> use an explizit return.
Instead of:
```smalltalk
	Connection>>connect
		self isConnected 
			ifFalse: [self connectConnection].
```
use:
```smalltalk
	Connection>>connect	
		self isConnected 
		        ifTrue: [^ self];
		     connectConnection.
```

### <a name="cond" /> Conditional Expression
For coding conditional expressions where both branches assign or return a value,
---> format conditionals so their value is used where it clearly expressess the intent of the method.
Instead of:
```smalltalk
	Class>>cost
		self isInitialized
			ifTrue: [^self calculateCost]
			ifFalse: [^0].
```
Use:
```smalltalk
	Class>cost
		^ self isInitialized
			ifTrue: [self calculateCost]
			ifFalse: [0].
```

### <a name="enumParam" /> Simple Enumeration Parameter
Call the parameter to an enumeration block "each". If there are nested enumeration blocks, append a descriptive word to all parameter names.
```smalltalk
	self children do: [self processchild: each].
	
	1 to: self width 
		do: [:eachX | 
			1 to: self height 
				do: [:eachY | ...]].
```

### <a name="cascade" /> Cascade
For sending several messages to the same receiver
---> use a Cascade:
```smaltalk
	self listPane parent
		color: Color black;
		height: 17;
		width: 11.
```

### <a name="yourself" /> Yourself
For using the value of a Cascade which last message does not return the receiver of the message
---> append "yourself" to the Cascade.
```smalltalk
	all := OrderedCollection new
		add: 5;
		add: 7;
		yourself.
```

### <a name="return" />  Interesting Return Value
Explicitly return a value only when you intend for the sender to use the value.

### <a name="methodTemplate" /> Method Template
```smalltalk
	message selector and argument names
		"A comment following comment guidelines."
		
		| temporary variables |
		
		statements
```
Don't forget the line breaks between comment, temporary variables and statements (even if there are no comments. Indent the comment and wrap the temporary variables with spaces.
### <a name="fullstop" /> Full Stop Symbol at the End
End statements with full stop like natural language statements (except return statements).

### <a name="blocks" /> Blocks
For Blocks with two or more statements end each with a ful stop.
```smalltalk
	self particles 
		do: [:particle | 
			particle stepAnimation: delta.
			particle progress >= 1 
				ifTrue: 
					[self endNode level: self endNode level + self output. 
					self removeMorph: particle.].].
```
The example above also shows indented block structure for easily following the control flow.
Give Blocks their own line(s) if they contain more than one statement or if there is an `ifFalse` for an `ifTrue`.  Put input parameter declaration on same line as the method call than break down (if there follows more than one statement).
	
