```smalltalk
| packages install archive |

packages := {'SystemsThinkingWorkbench-Core' . 'SystemsThinkingWorkbench-Test'}.
archive := ZipArchive new.
install := '| suite result tests |', Character cr.

packages do: [:package | 
	SystemOrganization fileOutCategory: package.
	archive addFile: package , '.st'.
	install := install , Character cr , 'self fileInPackageNamed: ''' , package , '.st''.'.].

install := install, '
tests := {STWNodeTest . STWConnectionTest . STWSimulationTest . STWResetTest . STWInteractionTest}.
suite := TestSuite new.
tests do: [:test | test addToSuiteFromSelectors: suite].
result := suite run.

(result hasFailures or: [result hasErrors])
	ifTrue:
		[(UserDialogBoxMorph confirm: ''Sytems Thinking Workbench could not be installed correctly.''
			title: ''Error'' trueChoice: ''Debug'' falseChoice: ''OK'')
			ifTrue: [suite debug]
			ifFalse:
				[SystemOrganization
					removeCategory: ''SystemsThinkingWorkbench-Core'';
					removeCategory: ''SystemsThinkingWorkbench-Test'']]
	ifFalse:
		[(UserDialogBoxMorph
			confirm: ''Sytems Thinking Workbench has been installed successfully.'', Character cr,
				''Would you like to read a short introduction?''
			title: ''Success'')
				ifTrue:
					[self halt. (Workspace openLabel: ''How to use'') model contents: (self zip contentsOf: ''tutorial.txt'')]].'.
archive addString: install as: 'install/preamble'.

archive addString:
'Use STWSimulation new openInWorld to open a simulation.

Use the green buttons to start, stop and reset the simulation.

Add a new node by double clicking anywhere.
Create a connection by dragging from one node to another.

Click on a Node or a Connection to get more options.' as: 'tutorial.txt'.

archive writeToFileNamed: 'STW.sar'.
```