# Future Plans

If there is something that you think would be useful please use the [Discussions](https://github.com/andrewrdavidson/PSQualityCheck/discussions) area and we can talk it through

## Release 1.0.x

- ~~Publish in PSGallery~~ (published here: https://www.powershellgallery.com/packages/PSQualityCheck)
- ~~Merge in the source~~ (is now here: [source](https://github.com/andrewrdavidson/PSQualityCheck/tree/main/Source))
- improve the quality of existing components
  - add unit tests [**IN PROGRESS**]
  - add integration tests
  - refactor to improve code clarity and consistency
  - improve error message/failed test messages so that they are more meaningful
- further testing on different platforms 
  - Server 2016
  - Server 2019
  - PowerShell 4.x ?
  - PowerShell 6.x
  - PowerShell 7.2
  - Extra PSScriptAnalyzer rules (used by VSCode)

## Release 1.1

- change `-SonarQubeRulesPath` to be more generic
  - allow parameter to take multiple sets of rules
  - modify tests to call PSScriptAnayzer with each rule set
- switch `-Path` parameter to only search that path for files
  - add a `-Recurse` flag to allow recursive search of paths
- add the ability to export the pester test results
- add ability to pass in Pester configuration object to allow for some configuration of running Pester tests

## Release 1.2

- add the ability to specify which checks to run (`-Include`)
- add the ability to specify which checks to not run (`-Exlude`)
- add new check(s):
  - whether or not unit tests exist for module functions

## Release 1.3

- add commandlets to manage the HelpElementRules.psd1 datafile for help comment quality checks
  - convert to json to allow support for PowerShell 4 ? (only if rest of system appears to work under PowerShell 4)
- add parameter to allow HelpElementsRules.psd1 file/location to be specified (`-HelpRules`)

## Release 1.4

- work out a way to handle public/private functions

## Release 1.5 and beyond

- create build system to auto-compile the module and publish to the PSGallery
- further improve help and wiki content