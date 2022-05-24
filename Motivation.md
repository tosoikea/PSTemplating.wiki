The goal of this module is to provide a simple way of **generating** values from a **scheme string** and **substitutional** values.

### Example Scenario

Given you want to generate account information based on general information present for a user.
A simple way would be based on string interpolation.
```powershell
$displayName = "{0}, {1}" -f $lastName, $firstName
```
If you now intend to generate multiple options for the display name to e.g. ensure uniqueness in the later stages of a creation process, the process can become tedious, depending on how we generate the options.
```powershell
$options = @()
# We e.g. simply count up
for( [int] $i = 1; $i -lt 10; $i++ ){
    $options += "{0} {1}, {2}" -f $lastName, $i, $firstName
}
```

