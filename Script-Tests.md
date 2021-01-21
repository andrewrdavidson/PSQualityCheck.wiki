# Script Tests

Test | Tag | Description
-----|-----|-------------
All|Script|This is the default action
check script has valid PowerShell syntax | | Check that the script file is a valid 
check help must contain required elements | | Using the HelpElementRules.psd1 validates that all the required elements specified exist in the help comments
check help must not contain unspecified elements | | Using the HelpElementRules.psd1 validates that all help comments don't contain any unspecified
check help elements text is not empty | | Check that the help elements are not empty
check help elements Min/Max counts are valid | | Check that the elements are within min/max boundaries
check script contains [CmdletBinding] attribute | | Check that function contains the [CmdletBinding] attribute
check script contains [OutputType] attribute | | Check that function contains the [OutputType] attribute
check script [OutputType] attribute is not empty | | Check that [OutputType] attribute is not empty
check script contains param attribute | | Check that the functions contains param block
check script param block variables have type | | Check that each parameter has a type
check .PARAMETER help matches variables in param block | | Check that the Parameters help matches param block
check script contains no PSScriptAnalyzer suppressions | | Check that there are no PSScriptAnalyzer suppressions
check script contains no PSScriptAnalyser failures | | Check that there are no PSScriptAnalyzer failures
check script contains no PSScriptAnalyser Extra rule failures | | Check that there are no PSScriptAnalyzer failures with the any extra rules
check Import-Module statements have valid format | | Check that the Import-Module statements include the Name and either RequiredVersion or MinimumVersion parameters