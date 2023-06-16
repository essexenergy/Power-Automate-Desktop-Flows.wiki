Returns the contents of a ZIP file which contains the content of files passed by input. This process creates the files in a temporary folder and ZIPs the temporary folder. The process then gets the content of the ZIPPED folder before deleting the folder. To set the location that the folder is ZIPPED, open the flow and change the value of the Temp Location. 

## Inputs
**Files *(JSON[ ])*:** An array of objects, with each object representing a file. Each object contains the properties:
- Filename: string - File name including extension
- FileContent: Base64 string -the  content of the  file

## Outputs
**Status Code *(Integer)*:** Indicates the status of the flow on termination

 0: Success

-1: Could not fetch files

-2: Cound not ZIP

-3: Could not CleanUp - could not delete the zip file

-4: Could not get Archive File Content

**ZIP Content *(JSON)*:** A stringified JSON object representing the content of the ZIP file. The object contains the properties:
- $content-type (string): mime-type, should always be `application/zip`
- $content (string): ZIP file encoded as a base64 string

## Samples

### Inputs

### Outputs

## Dependencies
💻 Create Local File

💻 Get Local File Content Using Path