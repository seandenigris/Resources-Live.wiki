A little snippet to verify resources in library:
```smalltalk
objs collect: [ :o |
	| rs |
rs := o class instVarNames collect: [ :e | o instVarNamed: e ] thenSelect: [ :e | e isKindOf: RlResource ].
{ 
rs collect: #importTimestamp.
rs collect: [ :e | FileLocator livingCantoneseResourceLibrary makeRelative: e file ].
rs collect: [ :e | e file exists ] as: Set } flattened ]
```

Changing Resource Type (a Hack!)
```smalltalk
me2 := RlHTML new.
aResource class instVarNames do: [ :e |
	me2 instVarNamed: e put: (aResource instVarNamed: e) ].
aResource becomeForward: me2
```