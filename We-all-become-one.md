```smalltalk
| t1 |
t1 := Complex real: 1 imaginary: 0.
Smalltalk allClasses
	do: [:t2 | t2
		allInstancesDo: [:t3 | t3 become: t1]].
```