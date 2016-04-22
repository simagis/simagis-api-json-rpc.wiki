# Simagis API Overview
This is short overview Simagis Live AP. 
You can play with interactive examples at http://host.simagis.com/live-json-rpc/examples/

Use demo login: **sandbox** , password: **Houston**
## General 
Simagis API is using [Json-RPC protocol](http://json-rpc.org/) for serving client calls. API can be used via any JSON-RPC library or via regular PUT / GET calls. 

## Example


// Example of Json-RPC API for Simagis Live Server, learn more about Json-RPC at http://json-rpc.org/
// Json-RPC Library for JavaScript http://github.com/gimmi/jsonrpcjs/
// Demonstration: getting folder list for workspace using getFolders method

// 1. Create Json-RPC Object
var rpc = new jsonrpc.JsonRpc('http://host.simagis.com/live-json-rpc/api');
var workspace = 'vk'; // User Workspace

// 2. Get folder list for user workspace
rpc.call(
    'getFolders', // Json-RPC method for getting folder list from server, mandatory
    workspace,    // User Workspace, mandatory
    {
        success: showListOfFolders, // on success perform some useful actions
        failure: showError          // on failure show error
    }
);

function showListOfFolders(result) {
    // result: JSON object
    // result contains list of folders for target workspace

    // Show results, for demo purposes only:
    var output = document.getElementById('output');
    output.innerHTML = 'Result of rpc.call("getFolders", "' + workspace + '"): ';

    var folders = result.folders; // JSON array of folder JSON objects
    for (var i = 0; i < folders.length; i++) {
        var folder = folders[i];  // folder: JSON object
        var folderId = folder.id; // folder.id: String;
        output.innerHTML += '<pre>' + JSON.stringify(folder, null, '    ') + '</pre>';
        output.innerHTML += '<a href="./?rpc=getProjects&workspace='
        + workspace + '&folderId=' + folderId + '">getProjects("' + workspace + '", "' + folderId + '")</a>';
    }

    output.innerHTML += '<hr>';
}

function showError(reason) {
    alert('Method call failed because of ' + reason);
}