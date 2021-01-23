For previous releases see [Release History](https://github.com/andrewrdavidson/PSQualityCheck/wiki/Release-History)

# Release 1.2

#### Release 1.2.1

- [x] add `-ProjectPath` to point to the root of a project and adjust tests accordingly
  - Gives the ability to host public and private functions and tests
- [x] add new check(s):
  - [x] whether `-ProjectPath` path adheres to project template layout (folder structure)
  - [x] when using `-ProjectPath` whether or not unit tests exist for module functions
  - [x] when using `-ProjectPath` public functions should have verb-noun format (e.g. Get-File)
  - [x] when using `-ProjectPath` private functions should not have `-` in them (e.g. GetFile)

# Release 1.3

#### Release 1.3.0

- [ ] add parameter to allow HelpElementsRules.psd1 file/location to be specified (`-HelpRulesPath`)
  - [ ] make the default to the same folder as the checks (therefore making the parameter optional)
- [ ] rename file to be HelpRules.psd1? to match parameter

#### Release 1.3.1

- [ ] update documentation to document project layout and additional test
- [ ] document HelpRules file format

# Release 1.4

#### Release 1.4.0

- [ ] add integration tests
    - [ ] module test
    - [ ] script test
    - [ ] code fixes from faults discovered by testing
- [ ] improve error message/failed test messages so that they are more meaningful

#### Release 1.4.1

- [ ] further testing on different platforms 
  - [x] Server 2016
  - [x] Server 2019
  - [ ] Linux (distros to be confirmed)
    - [x] Ubuntu 20.04
    - [ ] Other distros
  - [ ] PowerShell 4.x ?
  - [ ] PowerShell 6.x ?
  - [ ] PowerShell 7.2
  - [ ] Extra PSScriptAnalyzer rules (used by VSCode)
  - [ ] code fixes from faults discovered by testing
 
# Release 1.5 and beyond

#### Release versions to be confirmed

- create build system to auto-compile the module and publish to the PSGallery
- further improve help and wiki content

# Future Plans

If there is something that you think would be useful please use the [Discussions](https://github.com/andrewrdavidson/PSQualityCheck/discussions) area and we can talk it through
