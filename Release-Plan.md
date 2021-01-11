For previous releases see [Release History](https://github.com/andrewrdavidson/PSQualityCheck/wiki/Release-History)

# Release 1.0

#### Release 1.0.10 - **PREPARING RELEASE**

- [x] improve the quality of existing components
  - [x] add unit tests
    - [x] Convert-Help.Tests.ps1
    - [x] Export-FunctionsFromModule.Tests.ps1
    - [x] Get-FileContent.Tests.ps1
    - [x] Get-FileList.Tests.ps1
    - [x] Get-FunctionCount.Tests.ps1
    - [x] Get-ParsedContent.Tests.ps1
    - [x] Get-ParsedFile.Tests.ps1
    - [x] Get-ScriptParameters.Tests.ps1
    - [x] Get-Token.Tests.ps1
    - [x] Get-TokenComponent.Tests.ps1
    - [x] Get-TokenMarker.Tests.ps1
    - [x] Test-HelpForRequiredTokens.Tests.ps1
    - [x] Test-HelpForUnspecifiedTokens.Tests.ps1
    - [x] Test-HelpTokensCountIsValid.Tests.ps1
    - [x] Test-HelpTokensParamsMatch.Tests.ps1
    - [x] Test-HelpTokensTextIsValid.Tests.ps1
    - [x] Test-ImportModuleIsValid.Tests.ps1
    - [x] Test-ParameterVariablesHaveType.Tests.ps1
  - [x] code fixes from faults discovered by unit testing
  - [x] make tests follow Pester 5 rules (don't leave Pester 4isms in that just happen to work)
- [x] refactor to improve code clarity and consistency
  - [x] make sure the file references are all `-Path`?

**FURTHER TESTING**

- [x] further testing on different platforms 
  - [x] Server 2016
  - [x] Server 2019
  - [x] Linux (distros to be confirmed)
    - [x] Ubuntu 20.04

# Release 1.1

#### Release 1.1.0

- [ ] switch `-Path` parameter to only search that path for files
  - [ ] add a `-Recurse` flag to allow recursive search of paths

#### Release 1.1.1

- [ ] add the ability to export the pester test results (or pass pack the generated result objects)
- [ ] add ability to pass in Pester configuration object to allow for some configuration of running Pester tests
- [ ] look into Format-Pester for formatting results output

#### Release 1.1.2

- [ ] add integration tests
    - [ ] module test
    - [ ] script test
    - [ ] code fixes from faults discovered by testing
- [ ] improve error message/failed test messages so that they are more meaningful

#### Release 1.1.3 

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
 
# Release 1.2

#### Release 1.2.0

- [ ] change `-SonarQubeRulesPath` to have a more generic name (`-ExtraRulesPath` or `-ScriptAnalyzerRulesPath`)
  - [ ] allow parameter to take multiple sets of rules
  - [ ] modify checks to call PSScriptAnayzer with each rule set

# Release 1.3

#### Release 1.3.0

- [ ] add the ability to specify which checks to run (`-Include`)
  - [ ] if not specified then this will be equivalent to `-Include All`
- [ ] add the ability to specify which checks to not run (`-Exlude`)
  - [ ] if not specified then this will be equivalent to `-Exclude None`

#### Release 1.3.1

- [ ] add new check(s):
  - [ ] whether or not unit tests exist for module functions

# Release 1.4

#### Release 1.4.0

- [ ] add parameter to allow HelpElementsRules.psd1 file/location to be specified (`-HelpRulesPath`)
  - [ ] make the default to the same folder as the checks (therefore making the parameter optional)
- [ ] rename file to be HelpRules.psd1? to match parameter
- [ ] document HelpRules file format

#### Release 1.4.1

- [ ] add commandlets to manage the HelpElementRules.psd1 datafile for help comment quality checks
  - [ ] view rules
  - [ ] add rule
  - [ ] remove rule
  - [ ] update rule
  - [ ] validate rules
- [ ] convert HelpElementRules file to be json to allow support for PowerShell 4 ? (only if rest of system appears to work under PowerShell 4)

# Release 1.5

#### Release versions to be confirmed

- work out a way to handle public/private functions

# Release 1.6 and beyond

#### Release versions to be confirmed

- create build system to auto-compile the module and publish to the PSGallery
- further improve help and wiki content

# Future Plans

If there is something that you think would be useful please use the [Discussions](https://github.com/andrewrdavidson/PSQualityCheck/discussions) area and we can talk it through
