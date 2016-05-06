# Simagis Image Access API
This is short overview of Simagis Live **Image Access API**. This API provides access for third-party applications to image raster data, metadata, markers(annotations) and other server resources required for image analysis and visual recognition applications.

You can play with interactive examples at http://host.simagis.com/live-json-rpc/examples/
Use demo login: **api_sandbox** , password: **Demo**

You can also download from this repository and and try ready-to-use **dataset creation utility** that uses this API to create training data set from annotated whole slide images.

**Note:** This overview only covers basic API functions for getting data from the server. Full API also includes functions for sending results back to the server for visualization and reporting. To learn full features of API contact development team support@simagis.com
 
## General 
Simagis API is using [Json-RPC protocol](http://json-rpc.org/) for serving client calls. API can be used via any JSON-RPC library or via regular PUT / GET calls. 

## Example
This example provides walk through essential functions of API.

### 1. Get list of folders in workplace
Go to API example page: http://host.simagis.com/live-json-rpc/examples/ (Use demo login: **api_sandbox** , password: **Demo**)

Follow JavaScript example code on the left side of the page.

**Note:**  
* You can modify code on the left side of the page to experiment with functions
* As you go through example steps notice how URLs are formed in web browser, you can copy and use this format in PUT/GET calls

Click `Run Code` button to generate results on the right side of the page. You will see JSON statement returned by the call as well as link for next step

***

> Result of rpc.call("getFolders", "api_sandbox"):

> {
>     "projectCount": 1,
>     "name": ".root",
>     "id": "b87ab2c5-c128-4906-a08a-5a8f93e2dcdd"
> }

> getProjects("api_sandbox", "b87ab2c5-c128-4906-a08a-5a8f93e2dcdd")

> {
>     "projectCount": 3,
>     "name": "Folder1",
>     "id": "9edf6d75-7db7-47dc-883d-8acd7f7f58eb"
> }

> getProjects("api_sandbox", "9edf6d75-7db7-47dc-883d-8acd7f7f58eb")

> {
>     "projectCount": 2,
>     "name": "Folder2",
>     "id": "28f00455-6ab8-4d74-99a9-c0dd2c8e1570"
> }

> getProjects("api_sandbox", "28f00455-6ab8-4d74-99a9-c0dd2c8e1570")


***

### 2. Get list of projects from folder
**Note:**  
* images, slides, documents are called **projects** in Simagis Live
* Simagis server operates with two entities: **projects** and **folders** 
* There is only one level of folders in Simagis , folder can contain only projects, no other folders
* .root folder contains projects that are not in folders
* Each folder in the system has unique folderId that should be used in API calls
* Folders and projects are located in Workspaces.  Workspaces allow multiple users to use server independently

Click on `getProjects(...)` link to get the next API URL:http://host.simagis.com/live-json-rpc/examples/?rpc=getProjects&workspace=api_sandbox&folderId=9edf6d75-7db7-47dc-883d-8acd7f7f58eb

You can see that information from the previous step is encoded in URL including folderId and workspace name

Click `Run Code` button to get API response
Result of rpc.call method:

> {
>     "image": {
>         "width": 331896,
>         "height": 114664
>     },
>     "workspace": "api_sandbox",
>     "markerCount": 5,
>     "name": "2014-09-08 19.52.15.ndpi",
>     "id": "e331cbf4-3ec7-4cc8-b40c-cce13b002100",
>     "tags": [
>         "#epidermis-benign",
>         "Ki76"
>     ]
> }

> getMarkers("api_sandbox", "e331cbf4-3ec7-4cc8-b40c-cce13b002100")
> openImage("api_sandbox", "e331cbf4-3ec7-4cc8-b40c-cce13b002100")
> Live Image "2014-09-08 19.52.15.ndpi"
***

You get information about about projects in the folder. You can see all project attributes and access project with several 
API calls:
* **getMarkers** - will return list of annotations (markers) for the project (image)
* **openImage** - will return raster data of specified size from specified location
 from specified compression level of the image pyramid
* **Live Image** - will return a link to open image in we viewer

Follow links on example page to explore methods, settings and results 
