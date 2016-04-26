# Simagis API Overview
This is short overview of Simagis Live API. This API provides access for third-party applications to image raster data, metadata, markers(annotations) and other server resources required for image analysis and visual recognition applications.

You can play with interactive examples at http://host.simagis.com/live-json-rpc/examples/
Use demo login: **api_sandbox** , password: **Demo**

**Note:** This overview only covers basic API functions for getting data from the server. Full API also includes functions for sending results back to the server for visualization and reporting. To learn full features of API contact development team support@simagis.com
 
## General 
Simagis API is using [Json-RPC protocol](http://json-rpc.org/) for serving client calls. API can be used via any JSON-RPC library or via regular PUT / GET calls. 

## Example
This example provides walk through essential functions of API.

### 1. Get list of folders in workplace
Go to API example page: http://host.simagis.com/live-json-rpc/examples/ (Use demo login: **sandbox** , password: **Houston**)

Follow JavaScript example code on the left side of the page.

**Note:**  
* You can modify code on the left side of the page to experiment with functions
* As you go through example steps notice how URLs are formed in web browser, you can copy and use this format in PUT/GET calls

Click `Run Code` button to generate results on the right side of the page. You will see JSON statement returned by the call as well as link for next step

`Result of rpc.call("getFolders", "vk"):
{
    "projectCount": 131,
    "name": ".root",
    "id": "6a602c1b-3a56-40f3-98d2-5fe0d80f63a0"
}
getProjects("vk", "6a602c1b-3a56-40f3-98d2-5fe0d80f63a0")
`
### 2. Get list of projects from folder
**Note:**  
* images, slides, documents are called **projects** in Simagis Live
* Simagis server operates with two entities: **projects** and **folders** 
* There is only one level of folders in Simagis , folder can contain only projects, no other folders
* .root folder contains projects that are not in folders

Click on `getProjects` link to get the next API URL: http://host.simagis.com/live-json-rpc/examples/?rpc=getProjects&workspace=vk&folderId=6a602c1b-3a56-40f3-98d2-5fe0d80f63a0

You can see that information from the previous step is encoded in URL