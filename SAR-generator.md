Since the chair provided script does not meet our needs:

```smalltalk
| packages install archive |

packages := {'SystemsThinkingWorkbench-Core' . 'SystemsThinkingWorkbench-Test'}.
archive := ZipArchive new.
install := ''.

packages do: [:package | 
	SystemOrganization fileOutCategory: package.
	archive addFile: package , '.st'.
	install := install , Character cr , 'self fileInPackageNamed: ''' , package , '.st''.'.].

install := install , Character cr , 'UserDialogBoxMorph inform: ''Sytems Thinking Workbench has been installed.'''.
archive addString: install as: 'install/preamble'.

archive writeToFileNamed: 'STW.sar'.
```