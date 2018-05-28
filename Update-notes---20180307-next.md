The following compatibility changes have been made between release-20180307 and &lt;next release&gt;.
Please follow the instructions below *before* attempting to run the semi-automated mod updater.

## ColorValidator pre-set color choices
The `ColorValidator` definition in mod.yaml now accepts a `TeamColorPresets` definition.  The color picker preset list will be empty if this is not defined [see [#14853](https://github.com/OpenRA/OpenRA/pull/14853)].

## MiniYaml comment changes
The MiniYaml parser now parses comments instead of discarding them.  This means that they must now obey the standard rules for indentation.  You must manually search for comments and make sure that the comment character is indented at the appropriate level.  For example:
**INCORRECT**:
```
Packages:
# Load packages from the support directory
	~^Content/mymod
```

**CORRECT**:
```
Packages:
	# Load packages from the support directory
	~^Content/mymod
```

**INCORRECT**:
```
 pips:
 	groups:
 		Start: 8
 		Length: 10
 		Offset: 9, 5
 	medic:
 		Start: 20
#	ready:
#		Start: 3
#	hold:
#		Start: 4
 	tag-fake:
 		Start: 18
 		Offset: 0, 2
```

**CORRECT**:
```
 pips:
 	groups:
 		Start: 8
 		Length: 10
 		Offset: 9, 5
 	medic:
 		Start: 20
	#ready:
	#	Start: 3
	#hold:
	#	Start: 4
 	tag-fake:
 		Start: 18
 		Offset: 0, 2
```

