Stärkere Performance Tests:

```smalltalk
50 timesRepeat: [ self addNodeAt: (self width random)@(self height random)].
self nodes do: 
  [:a | self nodes do: 
    [:b | a ~= b ifTrue: 
      [a createConnectionFrom: b ofType: STWTransferConnection ] ] ].
```