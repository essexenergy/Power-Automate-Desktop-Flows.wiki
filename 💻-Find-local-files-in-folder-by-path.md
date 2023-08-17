This operation finds files within a folder using search or name pattern match.

## Inputs
**Search Filter *(string)*:** Used to match file names

**Search Folder *(string)*:** Absolute local path to the folder

**GetFullName *(boolean)*:** If true, then gets the absolute path of the file; otherwise, it gets the filename with the extension

## Outputs
**Status Code *(Integer)*:** - Indicates the flow status on termination.

 0: Success

-1: Failure

**File Names *(string [ ])*:** - Stringified array containing all file names found in the folder matching the search pattern

## Sample

### Inputs
**Search Filter** `*`

**Search Folder** `/`

**Get Full Name** `False`

### Outputs
**Status Code** `0`

**File Names**
```
[
"bootmgr",
"bootTel.dat",
"DumpStack.log.tmp",
"hiberfil.sys",
"pagefile.sys",
"swapfile.sys"]
```

## Dependancies

*No dependencies*

## Photos

![Find local files in folder by path](https://github.com/essexenergy/Power-Automate-Desktop-Flows/blob/main/Flows/%F0%9F%92%BB%20Find%20local%20files%20in%20folder%20by%20path/%F0%9F%92%BB%20Find%20local%20files%20in%20folder%20by%20path.png)