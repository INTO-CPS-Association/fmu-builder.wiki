# DEFINES
`defines.def` is an optional file that specifies definitions to be used in the build process.  
For example, if a source file contains: `#ifndef DISABLE_PREFIX` and you want to define `DISABLE_PREFIX` then add the following to `defines.def`
```DISABLE_PREFIX```

# BRANCHES
The branch `mwe_darwin64` contains a minimum working example that can be used to test CMAKE on mac.

# TESTING FMUs
There are two things involved in testing FMUs:
1. Try to load it - use the [FMUComplianceChecker](https://github.com/modelica-tools/FMUComplianceChecker)
2. Make sure that libraries are static linked, this is a requirement from FMI std. It is allowed to disregard libraries that exist on a standard target machine. See [STD p. 66 bottom](https://svn.modelica.org/fmi/branches/public/specifications/v2.0/FMI_for_ModelExchange_and_CoSimulation_v2.0.pdf).  
The dependencies of FMUs can be listed by the following commands:
    ```
    #!/bin/bash
    
    echo Listing dependencies
    
    echo
    echo *.dylib
    find . -name *.dylib -exec echo {} \; -exec /var/lib/osxcross/target/bin/x86_64h-apple-darwin15-otool -L {} \;
    
    echo
    echo *.so
    find . -name *.so -exec echo {} \; -exec ldd {} \;
    
    echo
    echo *.dll
    find . -name *.dll -exec echo {} \; -exec bash -c “x86_64-linux-gnu-objdump -p {} | grep ‘DLL Name:’” \;
    ```