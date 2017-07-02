### [Methods](#methods)

- [Composed Method](#composed)
- [Comments](#comments)
- [Constructor Methods](#constructors)
	- [Complete Creation Method](#complete)
	- [Creation Parameter Method](#param)
	- [Shortcut Constructor Method](#shortcut)
- [Converter](#converter)
	- [Converter Method](#converterM)
	- [Converter Creation Method](#converterCrea)
- [Query](#query)
- [Comparing](#comparing)
- [Reversing](#reversing)
- [Method Object](#methodObj)
- [Execute Around](#execute)
- [Debug Printing](#debugPrint)

### [Messages](#messages)

- [Choosing Method](#choosing)
- [Decomposing Method](#decomposing)
- [Dispatched Interpretation](#dispatch)
- [Double Dispatch](#doubleDis)
- [Mediating Protocol](#mediating)
- [Super](#super)
	- [Extending Super](#extending)
	- [Modifiying Super](#modifiying)
- [Delegation](#delegation)
	- [Simple Delegation](#simpleDel)
	- [Self Delegation](#selfDel)
- [Pluggable Behavoir](#plugBehavior)
- [Pluggable Selector](#plugSelector)
- [Pluggable Block](#plugBlock)
- [Collecting Parameter](#collectingParam)

### [State](#state) - [Instance Variables](#instanceVar)

- [Common State](#common)
- [Variable State](#variable)
- [Initialization](#init)
	- [Explicit Initialization](#explicit)
	- [Lazy Initialization](#lazy)
- [Access](#access)
	- [Constant Method](#constant)
	- [Direct Variable Access](#direct)
	- [Indirect Variable Access](#indirect)
	- [Collection Accessor Method](#collectionAccess)
	- [Enumeration Method](#enum)
- [Boolean Property Setting Method](#boolProp)

### [State](#state) - [Temporary Variables](#tempVar)

- [Caching Temporary Variables](#cachTemp)
- [Explaining Temporary Variables](#explainingTemp)
- [Reusing Temporary Variables](#reusingTemp)

### [Collections](#coll)

- [Classes](#collClasses)
	- [Interation](#iteration)
	- [OrderedCollection](#ordered)
	- [RunArray](#run)
	- [Set](#set)
	- [Equality Method](#equality)
	- [Hashing Method](#hash)
	- [Dictionary](#dictionary)
	- [SortedCollection](#sorted)
	- [Arrays](#array)
	- [Interval](#interval)
- [Collection Protocol](#collProtocol)
	- [IsEmpty](#empty)
	- [Includes](#includes)
	- [Concatenation](#concat)
	- [Enumeration](#enum)
	- [Collect](#collect)
	- [Select/Reject](#selRel)
	- [Detect](#detect)
	- [InjectInto](#inject)
- [Collection Idioms](#collIdioms)
	- [Duplicate Removing Set](#duplicateRem)
	- [Temporarily Sorted Collection](#tempSorted)
	- [Stack](#stack)
	- [Queue](#queue)
	- [Searching Literal](#searchLit)
	- [Lookup Cache](#lookup)
	- [Parsing Stream](#parsing)
	- [Concatenating Stream](#concatStream)


## <a name="methods" /> Methods

- **What**, not how: name the method after what they accomplish `searchFor:` vs. `linearSearchFor:`
#### <a name="comments" /> Method Comments

- at the beginning of the method
- important information that is not obvious from the code
- Like a sentence, start upper-case and end with a dot
- only classes/methods/variables are capitalized
##### <a name="composed" /> Composed Method
---> **ONE** identifiable task per method 
==> small methods, each **a few lines** long

#### <a name="constructors" /> Constructor Methods
##### <a name="complete" /> 1. Complete Creation Method
Methods like `Point new x: 0; y: 0.` (especially more complex ones) makes it hard too find out what is required and what is optional in creating an instance.
---> pass **ALL** required parameters to a method that create well-formed instances, (**no series of messages** to a new instance)
```smalltalk
Point class >> x: aNumber y: anotherNumber
```

##### <a name="param" /> 2. Creation Parameter Method
in Complete Creation Methods, do not use several Setting Methods to set instance variables, Setting Methods could become complex
--> create a **single method for setting all variables** prefacing with 'set'

```smalltalk
Point class >> x: xInteger y: yInteger 
	^ self new 
		setX: xInteger 
		setY: yInteger
```

##### <a name="shortcut" /> 3. Shortcut Constructor Method
when Complete Creation Method is too wordy or miseading, send a **message to one of the arguments**, that turns around and sends the longer form
The Complete Creation Method:
```smalltalk
Point class >> x: xInteger y: yInteger 
	^ self new 
		setX: xInteger 
		setY: yInteger
```
The Constructor Method:
```smalltalk
Number >> @ aNumber
	^ Point
		x: self 
		y: aNumber
```
NO MORE THAN THREE SHORTCUTS PER SYSTEM!

#### <a name="converter" /> Converter 

##### <a name="converterM" /> 1. Converter Method
---> a method in the object to be converted, that converts to the new object 
---> prefacing with 'as' followed by the class of the result object
```smalltalk
Collection >> asSet
```
THE CLASSES TO BE CONVERTED MUST SHARE AN ABSTRACT CLASS!

##### <a name="converterCrea" /> 2. Converter Creation Method
when there are too much Converter Methods, make a **Complete Creation Method** that takes the **object(s) to be converted as arguments**
like `Date class>>fromString:` instead of `String >> asDate`

##### <a name="query" /> Query Method
A method that tests a property of an object should not one of two objects, but returning a Boolean as state of the property.
A name that is too simple leads to confusion: `Switch >> on` Does that mean 'Is it on?' or 'Make it on' ?
---> Name it by **prefacing the property name with a form of 'be' **like `Switch >> isOn`

##### <a name="comparing" /> Comparing Method
Most uses of sorting require more flexibilty than can be provided by a single comparison order.
---> Instead of putting a kind of object into a SortedCollection and use `SortedCollection >> sort: aSortBlock`,** implement '<' to return true if the receiver should be ordered before the argument**

##### <a name="reversing" /> Reversing Method
For a smooth flow of messages, code a method on the parameter.
```smalltalk
Stream >> print: anObject
	anObject printOn: self.
	
Point >> printOn: aStream
	aStream
		print: x;
		nextPutAll: ' @ ';
		print y.
```

##### <a name="methodObj" /> Method Object
When you have a method where many lines of code share many arguments and temporary variables, 
---> **create a class named after the method**.

- instance variable for receiver of original method, each argument/temporary variable
- Constructor Method taking original receiver and method arguments
- body of original method into one instance method, #compute
- Replace orginial method with one which creates an instance of the new class and sends it #compute

##### <a name="execute" /> Execute Around Method
For representing pairs of actions that have to be taken together (e.g. a opened file has to be closed), 
---> define a method taking a Block as argument. 

- named like: appending 'During: aBlock' to the name of first method
- in body of the Execute Around Method, invoke first method, evaluate Block, invoke second method
- probably wrap the block in exception handler
```smalltalk
File >> openDuring: aBlock
	self open.
	[aBlock value] ensure: [self close].
```

##### <a name="debugPrint" /> Debug Printing Method
An object should print itself by default by **overriding `printOn:` **to provide an objects structure to programmer.

## <a name="messages" /> Messages

Rather than invoke a routine directly, invoke a named message and let the receiving object decide what to do with it.
---> Use delegation to get another object to do work for you.

#### <a name="choosing" /> Choosing Method

- like case statement in procedural languages
- For executing one of several alternatives, transform code like:
```smalltalk
responsible := (anEntry isKindOf: Film)
	ifTrue: [anEntry producer]
	ifFalse: [anEntry author]
```
into:
```smalltalk
Film >> responsible
	^ self producer
Entry >> responsible
	^ self author
	
responsible := anEntry responsible
```
e.g. `Number >> + aNumber`

#### <a name="decomposing" /> Decomposing Message
For invoking parts of a computation, send several messages to 'self'.

#### <a name="dispatch" /> Dispatched Interpretation
If two object should cooperate but one conceals its representation, 
---> send a message to encoded object and pass a parameter to which the encoded object will send decoded messages.
e.g. `Collection >> do:`

#### <a name="doubleDis" /> Double Dispatch
If logic to be invoked depends not just on the
class of the receiver, but the class of one of the arguments as well, 
---> send a message to the argument, append the class name of receiver to selector and pass receiver as argument.

#### <a name="mediating" /> Mediating Protocol
If two objects need to remain independent, refine protocol between the objects so the words used are **consistent**,
### <a name="super" /> Super
Invoke superclass behavior by sending a message to 'super' instead of 'self'.

#### <a name="extending" /> Extending Super
Override a methode and send message to super in the overriding method.
```smalltalk
BorderedFigure >> display
	super display.
	self displayBorder.
```

#### <a name="modifiying" /> Modifying Super
Override a method and invoke 'super', then execute the code to modify the results.
```smalltalk
SuperFigure >> initialize
	color := Color white.
	size := 0@0.
	
SubFigure >> initialize
	super initialize.
	color := Color beige.
```
### <a name="delegation" /> Delegation
For sharing implementation without inheritance, pass part of the work on to another object.

#### <a name="simpleDel" /> Simple Delegation
If delegate need know nothing about original object, delegate the **message unchanged**.
```smalltalk
Vector >> do: aBlock
	elements do: aBlock.
```
#### <a name="selfDel" /> Self Delegation
If identity of original object or some of its state is needed by the delegate, pass along delegating object in an additional parameter called 'for'.
```smalltalk
Dictionary >> at: keyObject put: valueObject
	self hashTable
		at: keyObject
		put: valueObject
		for: self.
```

### <a name="plugBehavior" /> Pluggable Behavoir
How can you specify different logic in different instances, without changing classes at runtime or creating lots of little classes won’t work?
---> Add a variable that will be used to trigger different behavior.
HIDE THE IMPLEMENTATION OF PLUGGABILITY!

#### <a name="plugSelector" />Pluggable Selector
For simple behavior changes, add a variable that contains a selector to be performed. Create a Composed Method that simply performs the selector.
```smalltalk
ListPane >> initialize
	printMessage := #printString.
	
ListPane >> printElement: anObject
	^ anObject perform: printMessage
```

#### <a name="plugBlock" />Pluggable Block
If you need complex Pluggable Behavior that is not worth it own class, 
---> add an instance variable to store a Block. Create a Composed Method to evaluate the Block. 
```smalltalk
Car >> speedAdaptor
	^ PluggableAdaptor
		getBlock: [self speed]
		setBlock: [:newSpeed | self speed: newSpeed]
		
PluggableAdaptor >> value
	^ getBlock value
```

#### <a name="collectingParam" />Collecting Parameter
If you wanna return a collection of results of several methods, 
--> add a parameter that collects their results to of the submethods.
```smalltalk
marriedMenAndUnmarriedWomen
	| result |
	result := OrderedCollection new.
	self addMarriedMenTo: result.
	self addUnmarriedWomenTo: result.
	^ result
```

## <a name="state" /> State

### <a name ="instanceVar" /> Instance Variables
Name them for the role they play in computation. (plural if variable hold a Collection)
instead of `t1 t2` use `x y` for horizontal and vertical position
##### <a name="common" /> Common State
For representing state, different values existing in all instances
---> declare an **instance variable** in the class.
```smalltalk
Object subclass: #Point
	instanceVariableNames: 'x y'
```

##### <a name="variable" /> Variable State
For representing state that varies from instance to instance
---> put variables only some instances will have in a Dictionary stored in an instance variable 'properties'
For accessing properties implement `probertyAt: aSymbol` and `propertyAt: aSymbol put: anObject`
```smalltalk
HttpRequest	>>	initialize
	super initialize.
	properties := IdentityDictionary new.
	
HttpRequest >> propertyAt: aSymbol
	^ properties at: aSymbol
```

#### <a name="init" /> Initialization
##### <a name="explicit" /> Explicit Initialization
For initializing instance variables to their default value
---> implement a method 'initialize' which sets all the values explicitly and override the class message new to invoke it on new instances.
```smalltalk
Timer >> defaultMillisecondPeriod
	^1000
	
Timer >> initialize
	count := 0.
	period := self defaultMillisecondPeriod.
	
Timer class >> new
	^ self basicNew initialize
```

##### <a name="lazy" /> Lazy Initialization
For more **flexibility** (e.g. of code to be subclassed by others) 
---> write a Getter Method and initialize the variable with a **Default Value Method** (this could easily overriden in a subclass)
```smalltalk
Timer >> count
	count isNil ifTrue: [count := defaultCount].
	^ count
	
Timer >> defaultCount
	^0
```

#### <a name="access" /> Access
##### <a name="constant" /> Constant Method
For coding a constant
---> create a method that returns the constant.
```smalltalk
ListPane >> singleSelectPolicy
	^ 15
ListPane >> singleSelect
	self selectionPolicy: self singleSelectPolicy.
```

##### <a name="direct" /> Direct Variable Access
Access and set an instance variable directly:
```smalltalk
A := segment via - segment start.
```

##### <a name="indirect" /> Indirect Variable Access
Access and set only through Getter and Setter:
```smalltalk
A := self segment via - self segment start.
```
ALWAYS USE GETTER AND SETTER!

##### <a name="collectionAccess" /> Collection Accessor Method
For providing access to an **instance variable which holds a collection** 
---> provide methods which implement Delegation to the collection.
Add the name of collection to collection message or find a word from domain that makes more sense:
```smalltalk
Department >> addEmployee: anEmployee
	self clearTotalSalary.
	employees add: anEmployee.
	
Departement >> employs: anEmployee
	^ employees includes: anEmployee
```

##### <a name="enumM" /> Enumeration Method
For providing safe, general access to collection elements
---> implement method which executes a Block for each element.
Name it with name of collection followed by 'Do:'.
```smalltalk
Department >> employeesDo: aBlock
	employees do: aBlock.
```

#### <a name="boolProp" /> Boolean Property Setting Method
For setting a boolean property
---> create two methods starting with 'be' (one for property, one for negation) 
If the client does not want to know about the current state, create a third method starting with 'toggle'
```smalltalk
beVisible / beInvisible / toggleVisible
```

### <a name="tempVar" /> Temporary Variables
Name them for the role they play in computation. NO `| temp |`!!
```smalltalk
| result |
result := OrderedCollection new.
```

#### <a name="cachTemp" /> Caching Temporary Variables
For improving the performance
---> use a temporary variable instead of an expression:
```smalltalk
| bounds |
bounds := self bounds.
self children do: [:each | ...bounds...].
```
instead of:
```smalltalk
self children do: [:each | ...self bounds...]
```
#### <a name="explainingTemp" /> Explaining Temporary Variables
For simplifying a complex expression 
---> assign value of a subexpression to temporay variable
```smalltalk
lastIndex := self size.
```

#### <a name="reusingTemp" /> Reusing Temporary Variables
instead of:
```smalltalk
stream next = a ifTrue: [...].
stream next = b ifTrue: [...].
stream next = c ifTrue: [...].
```
use a temporary variable: 
```smalltalk
| token |
token := stream next.
token = a ifTrue: [...]
...
```
## <a name="coll" /> Collections
### <a name="collClasses" /> Classes
For representing a **one-to-many** relationship
--> use a Collection.
#### <a name="iteration" /> Iteration
```smalltalk
aCollection do: [:each | ... each ...].
```
#### <a name="ordered" /> OrderedCollection
Use OrderedCollection as your default dynamically sized collection.
```smalltalk
Document >> paragraphs
	paragraphs ifNil: [paragraphs := OrderedCollection new].
	^ paragraphs
	
Document >> addParagraph: aParagraph
	self paragraphs add: aParagraph.
```

#### <a name="run" /> RunArray
For compactly coding an OrderedCollection or Array where you have **the same element many times**
---> use a RunArray to compress long runs of the same element.
Instead of:
```smalltalk
#(plain plain plain plain plain bold bold bold bold plain plain plain plain plain)
```
do this:
```smalltalk
5-#plain 4-#bold 5-#plain
```
#### <a name="set" /> Set
For eliminating duplicates in a Collection
--> create a Set.
```smalltalk
s := Set new.
s add: abc.
s occurencesOf: abc. --> 1
s add: abc.
s occurencesOf: abc. --> 1
s remove: abc.
s occurencesOf: abc. --> 0
```
#### <a name="equality" /> Equality Method
If you will be putting objects in a Collections or using them with other objects that define
equality, define a method called “=“. If you will be putting your objects in Collections with
other objects, protect the implementation of “=“ so only objects of the same class will be fully
tested for equality.
```smalltalk
Book >> = aBook
	(aBook isMemberOf: self class) ifFalse: [^ false].
	^ self author = aBook author & (self title = aBook title)
```
You may need Double Dispatch for complex multi-class equality tests.

#### <a name="hash" /> Hashing Method
If you override “=“ and use the object with a hashed Collection, override “hash” so that two
object that are equal return the same hash value.
```smalltalk
Book >> hash
	^ self title hash bitXor: self author hash
```

#### <a name="dictionary" /> Dictionary
For mapping one kind of objects to another
--> use a Dictionary.
```smalltalk
result := Dictionary new.
	result
		at: foreground
		put: Color beige.
```
If you implement an Equality Method for Dictionary keys you **must** also implement a Hashing
Method.

#### <a name="sorted" /> SortedCollection
Set its sort block if you want to sort by some criteria other than “<“.
```smalltalk
childrenByAge
	^ self children asSortedCollection: [:a :b | a age < b age]
```

#### <a name="array" /> Arrays
Creating
```smalltalk
children := Array new: anInteger.
```
Adding elements
```smalltalk
children add: anObject
```
Allocating a new Array with added element or without
```smalltalk
children := children copyWith: anObject

children := children copyWithout: anObject
```
Use a ByteArray to store SmallIntegers in the range 0..255. Use an Interval to represent an Array of
sequential Numbers. Use a RunArray to compactly store Arrays that have long runs of repeated
elements.

#### <a name="interval" /> Interval
For coding a collection of numbers in sequence
---> use an Interval with start, stop and (optional) a step value.
`Number >> to: and to:by:` are Shortcut Constructor Methods
```smalltalk
1 to: 20 do: [:each | ].	"One to ten"
0 to: 50 by: 2.			"Even numbers from zero to fifty"
99 to: 0 by: -3.		"Count down from 99 by threes"
```

### <a name="collProtocol" /> Collection Protocol
#### <a name="empty" /> IsEmpty
Send isEmpty to test whether a collection is empty (has no elements). Use notEmpty to test
whether a collection has elements.
```smalltalk
aCollection isEmpty.
aCollection ifEmpty: [].
aCollection
	ifEmpty: []
	ifNotEmpty: [].
```

#### <a name="includes" /> Includes
```smalltalk
aCollection includes: anObject.
collection1 select: [:each | collection2 includes: each].
```

#### <a name="concat" /> Concatenation
For putting two collections together
---> sending ',' to the first with the second as an argument.
```smalltalk
self error: anInteger asString, is too many objects for , aString.
```

#### <a name="enum" /> Enumeration
For executing code across a collection
--> use the enumeration messages to spread a compuation across a collection.

##### <a name="do" /> Do
For executing code for each element in a collection
---> send `do:` to it.
```smalltalk
aCollection do: [:each | ... each ...].
```

#### <a name="collect" /> Collect
For not operating on the objects in a collection, but the result of a message sent to each object in the collection
---> use `collect:` to create a new collection with each element of the original collection.
instead of:
```smalltalk
self children do: [:each | self passJudgement: each hairStyle].
self children do: [:each | self trim: each hairStyle].
...
```
use:
```smalltalk
childrenHairStyles
	^ self children collect: [:each | each hairStyle]
	
self childrenHairStyles do: [:each | self passJudgement: each].
self childrenHairStyles do: [:each | self trim: each].
```

#### <a name="selRel" /> Select/Reject
For filtering out a part of a collection
----> use `select:`or `reject:` to return new collections containing only **elements of interest.**
```smalltalk
responsibleChildren
	^ self children select: [:each | each isResponsible]
```
#### <a name="detect" /> Detect
#### <a name="inject" /> InjectInto

### <a name="collIdioms" /> Collection Idioms
#### <a name="duplicateRem" /> Duplicate Removing Set
#### <a name="tempSorted" /> Temporarily Sorted Collection
#### <a name="stack" /> Stack
#### <a name="queue" /> Queue
#### <a name="searchLit" /> Searching Literal
#### <a name="lookup" /> Lookup Cache
#### <a name="parsing" /> Parsing Stream
#### <a name="concatStream" /> Concatenating Stream
## Classes
## Formatting