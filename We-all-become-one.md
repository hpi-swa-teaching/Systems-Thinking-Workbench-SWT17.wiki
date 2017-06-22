```smalltalk
| t1 |
	t1 := Complex real: 1 imaginary: 0.
	^ (UserDialogBoxMorph
			confirm: 'Shall we all become one?'
			title: 'Please choose.'
			trueChoice: 'The process cannot be stopped.'
			falseChoice: 'sudo kill')
		ifTrue: [Smalltalk allClasses
				do: [:t2 | t2
						allInstancesDo: [:t3 | t3 become: t1]]].
```