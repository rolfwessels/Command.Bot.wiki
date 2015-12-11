# New release

* run go test 
* ensure that all tests pass
* update the version number in _Command.Bot.build.ps1_ file if needed
* ```go full -properties @{buildConfiguration='Release'}```