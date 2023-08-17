# 💻 Desktop Flows

## Overview
The purpose of this solution is to provide automation tools for a local machine

## Flows
- [💻 Create Local File](https://github.com/essexenergy/Power-Automate-Desktop-Flows/wiki/%F0%9F%92%BB-Create-Local-File)
- [💻 Find local files in folder by path](https://github.com/essexenergy/Power-Automate-Desktop-Flows/wiki/%F0%9F%92%BB-Find-local-files-in-folder-by-path)
- [💻 Get Local File Content Using Path](https://github.com/essexenergy/Power-Automate-Desktop-Flows/wiki/%F0%9F%92%BB-Get-Local-File-Content-Using-Path)
- [💻 ZIP Folder](https://github.com/essexenergy/Power-Automate-Desktop-Flows/wiki/%F0%9F%92%BB-ZIP-Folder)

## Connections
- [🔌 💻 Desktop Connection](https://github.com/essexenergy/Power-Automate-Desktop-Flows/wiki/%F0%9F%94%8C-%F0%9F%92%BB-Desktop-Connection)


## Requirements
- Power Automate Premium (if used in the cloud)
- Power Automate Desktop

## Getting Started
You can only import one flow at a time. The definition of each flow is in the [Flows](https://github.com/essexenergy/Power-Automate-Desktop-Flows/tree/main/Flows) folder. When there is a flow that you want to import into your desktop environment, you must take the following steps:
1. Check if there are any dependencies for the flow. If there are dependencies, you must import those flows first
1. Open `Power Automate Desktop`
1. Create a new flow with the same name as the flow you wish to import

![Create Flow](https://github.com/essexenergy/Power-Automate-Desktop-Flows/blob/main/WikiPhotos/CreateFlow.png)

1. Open the text file in [Flows](https://github.com/essexenergy/Power-Automate-Desktop-Flows/tree/main/Flows)
1. Copy the text contents

![Copy Data](https://github.com/essexenergy/Power-Automate-Desktop-Flows/blob/main/WikiPhotos/CopyData.png)

1. Right click `Main` in `Power Automate Desktop` and select `Paste`
1. Add Input/output variables. When you copy and paste a desktop flow, the input/output variables are not imported. Each flow has inputs/outputs listed on the wiki page for the flow. There is also an image in each flow folder that shows the inputs/outputs. 

![paste Data](https://github.com/essexenergy/Power-Automate-Desktop-Flows/blob/main/WikiPhotos/pasteData.png)

**If there are any subflows:**
If there are subflows this would be apparent by a `subflows` folder. Do the following for each subflow
1. Create a subflow with the same name

![create Subflow](https://github.com/essexenergy/Power-Automate-Desktop-Flows/blob/main/WikiPhotos/createSubflow.png)

1. Open the subflow text file
1. Copy the contents of the subflow text file
1. Paste the contents of the text file into the flow creation pane (right-click the subflow name and pick Paste)



