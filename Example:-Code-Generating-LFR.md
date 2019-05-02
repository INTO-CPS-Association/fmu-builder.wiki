To test the FMU Builder it is possible to use the [line_following_robot.fmu](line_following_robot.fmu) attached,
which only has the binaries for linux64.
The FMU Builder will produce an FMU with binaries for Windows, Linux, and Mac.

It has been important to specify the SourcesFiles tag in the modelDescription.xml file:
 ```xml
  <SourceFiles>			
	<File name="fmu.c" />
	<File name="skeleton.c" />
	<File name="misraC/line_following_robot.c" />
  </SourceFiles>
```