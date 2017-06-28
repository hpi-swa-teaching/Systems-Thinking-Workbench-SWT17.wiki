```smalltalk
| one |
one := Complex real: 1 imaginary: 0.
Smalltalk allClasses
	do: [:c | c
		allInstancesDo: [:each | each become: one]].

| one |
one := Complex real: 1 imaginary: 0.
Smalltalk allClasses
	do: [:c | c
		allInstances do: [:each | each become: one] without: one].
```