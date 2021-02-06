# Documentation for octyne-api 1.0.0

## Classes

<dl>
<dt><a href="#OctyneError">OctyneError</a></dt>
<dd><p>An error sent back by Octyne after making a request.</p>
</dd>
<dt><a href="#Client">Client</a></dt>
<dd><p>The Octyne API client.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#OctyneApi">OctyneApi(url, info)</a> ⇒ <code><a href="#Client">Client</a></code></dt>
<dd><p>A function to initialise an Octyne API {Client}.
Requires either a username/password pair or a token.</p>
</dd>
</dl>

<a name="OctyneError"></a>

## OctyneError
An error sent back by Octyne after making a request.

**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| code | <code>number</code> | The HTTP response code sent by Octyne. |
| name | <code>string</code> | Constant set to the value OctyneError. |


* [OctyneError](#OctyneError)
    * [new OctyneError(message, code)](#new_OctyneError_new)
    * [.format()](#OctyneError+format) ⇒ <code>string</code>

<a name="new_OctyneError_new"></a>

### new OctyneError(message, code)
The constructor for an OctyneError.


| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | The error message sent by Octyne. |
| code | <code>number</code> | The HTTP response code sent by Octyne. |

<a name="OctyneError+format"></a>

### octyneError.format() ⇒ <code>string</code>
**Kind**: instance method of [<code>OctyneError</code>](#OctyneError)  
**Returns**: <code>string</code> - The error in string format.  
<a name="Client"></a>

## Client
The Octyne API client.

**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| info | <code>Object</code> | An object containing the URL, username, password and token to Octyne. |
| info.url | <code>string</code> | The URL to the Octyne instance. |
| [info.username] | <code>string</code> | The username of the Octyne user. |
| [info.password] | <code>string</code> | The password of the Octyne user. |
| [info.token] | <code>string</code> | The token of the Octyne user. |


* [Client](#Client)
    * [new OctyneClient(url, info)](#new_Client_new)
    * [.getServers()](#Client+getServers) ⇒ <code>Object</code>
    * [.login()](#Client+login) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.logout()](#Client+logout) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.getTicket()](#Client+getTicket) ⇒ <code>Promise.&lt;string&gt;</code>
    * [.openConsole(server, [ticket])](#Client+openConsole) ⇒ <code>Promise.&lt;WebSocket&gt;</code>
    * [.startServer(server)](#Client+startServer) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.stopServer(server)](#Client+stopServer) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.getFile(server, file, stream)](#Client+getFile) ⇒ <code>Promise.&lt;Buffer&gt;</code> \| <code>ReadableStream</code>
    * [.getFiles(server, directory)](#Client+getFiles) ⇒ <code>Promise.&lt;Array.&lt;Object&gt;&gt;</code>
    * [.createFolder(server, directory)](#Client+createFolder) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.moveFile(server, oldpath, newpath)](#Client+moveFile) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.copyFile(server, oldpath, newpath)](#Client+copyFile) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.renameFile(server, oldpath, newname)](#Client+renameFile) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.deleteFile(server, path)](#Client+deleteFile) ⇒ <code>Promise.&lt;void&gt;</code>
    * [.getServer(server)](#Client+getServer) ⇒ <code>Promise.&lt;Object&gt;</code>
    * [.request(endpoint, options)](#Client+request) ⇒ <code>Promise.&lt;Object&gt;</code>

<a name="new_Client_new"></a>

### new OctyneClient(url, info)
The constructor for the Octyne API client.
Requires either a username/password pair or a token.


| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | The URL to the Octyne instance. |
| info | <code>Object</code> | An object containing either a username/password pair or an Octyne token. |
| [info.username] | <code>string</code> | A string containing the username to log into Octyne with. |
| [info.password] | <code>string</code> | A string containing the password to log into Octyne with. |
| [info.token] | <code>string</code> | A string containing the token to authenticate to Octyne with. |

<a name="Client+getServers"></a>

### client.getServers() ⇒ <code>Object</code>
Get all the servers running on this Octyne instance.
The object returned has server names as keys, and numbers as the status for the server.
0 indicates offline, 1 indicates online, 2 indicated crashed.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Object</code> - Returns an object containing server names as keys, and a number as value.  
<a name="Client+login"></a>

### client.login() ⇒ <code>Promise.&lt;void&gt;</code>
Logs into Octyne using the username/password pair provided and retrieves the token and saves it.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves when login succeeds, and rejects if failed.  
<a name="Client+logout"></a>

### client.logout() ⇒ <code>Promise.&lt;void&gt;</code>
Invalidates the stored token by logging out of Octyne.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves after logout, and rejects if failed.  
<a name="Client+getTicket"></a>

### client.getTicket() ⇒ <code>Promise.&lt;string&gt;</code>
Returns an Octyne one-time ticket which is used for console/file downloads on browser.
They expire within 120 seconds and can only be used by the IP address that requested it.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;string&gt;</code> - A Promise which resolves with a string containing the ticket.  
<a name="Client+openConsole"></a>

### client.openConsole(server, [ticket]) ⇒ <code>Promise.&lt;WebSocket&gt;</code>
Connects to the console of a process running on Octyne, and returns a WebSocket connection in a Promise.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;WebSocket&gt;</code> - A Promise which resolves with a WebSocket when the connection succeeds.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server, which console is to be connected to. |
| [ticket] | <code>string</code> \| <code>boolean</code> | If an Octyne ticket should be used. If a string is passed, it is used as ticket. Default: window !== 'undefined' |

<a name="Client+startServer"></a>

### client.startServer(server) ⇒ <code>Promise.&lt;void&gt;</code>
Starts a process on Octyne, given the name of the process.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves after the request, and rejects on error.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne process to start. |

<a name="Client+stopServer"></a>

### client.stopServer(server) ⇒ <code>Promise.&lt;void&gt;</code>
Stops a process on Octyne, given the name of the process.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves after the request, and rejects on error.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne process to stop. |

<a name="Client+getFile"></a>

### client.getFile(server, file, stream) ⇒ <code>Promise.&lt;Buffer&gt;</code> \| <code>ReadableStream</code>
Get a file from an Octyne server process directory.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;Buffer&gt;</code> \| <code>ReadableStream</code> - A ReadableStream if stream is true, else a Promise with a Buffer, with the file data.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server from which to get the file. |
| file | <code>string</code> | The path to the file to download. |
| stream | <code>boolean</code> | Whether or not to return a ReadableStream (performant for large files). If Octyne responds with an non-2xx HTTP status code, this option will be ignored. |

<a name="Client+getFiles"></a>

### client.getFiles(server, directory) ⇒ <code>Promise.&lt;Array.&lt;Object&gt;&gt;</code>
Gets the contents of the provided folder in an Octyne server process directory.
Each file in the array returned is in the following format:
{ name: string, size: number, lastModified: number, folder: boolean, mimeType: string }

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;Array.&lt;Object&gt;&gt;</code> - A Promise containing an array of objects, in the format given in the description.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server from which to get the folder contents. |
| directory | <code>string</code> | Path to the folder in the Octyne server process directory. |

<a name="Client+createFolder"></a>

### client.createFolder(server, directory) ⇒ <code>Promise.&lt;void&gt;</code>
Creates a folder in an Octyne server process directory.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves on success and rejects on failure.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server where the folder needs to be created. |
| directory | <code>string</code> | Path to the directory which needs to be created. |

<a name="Client+moveFile"></a>

### client.moveFile(server, oldpath, newpath) ⇒ <code>Promise.&lt;void&gt;</code>
Moves a file/folder within an Octyne server process directory.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves on success and rejects on failure.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server wherein which the file/folder needs to be moved. |
| oldpath | <code>string</code> | The path where the current file/folder is located. |
| newpath | <code>string</code> | The new path where the file/folder needs to be moved. |

<a name="Client+copyFile"></a>

### client.copyFile(server, oldpath, newpath) ⇒ <code>Promise.&lt;void&gt;</code>
Copies a file/folder within an Octyne server process directory.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves on success and rejects on failure.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server wherein which the file/folder needs to be moved. |
| oldpath | <code>string</code> | The path where the current file/folder is located. |
| newpath | <code>string</code> | The new path where the file/folder needs to be copied to. |

<a name="Client+renameFile"></a>

### client.renameFile(server, oldpath, newname) ⇒ <code>Promise.&lt;void&gt;</code>
Renames a file/folder in an Octyne server process directory.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves on success and rejects on failure.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server where the file/folder needs to be renamed. |
| oldpath | <code>string</code> | The path where the current file/folder is located. |
| newname | <code>string</code> | The new name of the file/folder. |

<a name="Client+deleteFile"></a>

### client.deleteFile(server, path) ⇒ <code>Promise.&lt;void&gt;</code>
Deletes a file/folder in an Octyne server process directory.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;void&gt;</code> - A Promise which resolves on success and rejects on failure.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server where the file/folder needs to be deleted. |
| path | <code>string</code> | Path to the file/folder which needs to be created. |

<a name="Client+getServer"></a>

### client.getServer(server) ⇒ <code>Promise.&lt;Object&gt;</code>
Gets info on an Octyne server process.
The Object returned is: { status, cpuUsage, memoryUsage, totalMemory, uptime, serverVersion } where only serverVersion is a string.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A Promise containing an Octyne server process object.  

| Param | Type | Description |
| --- | --- | --- |
| server | <code>string</code> | The name of the Octyne server process. |

<a name="Client+request"></a>

### client.request(endpoint, options) ⇒ <code>Promise.&lt;Object&gt;</code>
Make a manual request to an Octyne endpoint.

**Kind**: instance method of [<code>Client</code>](#Client)  
**Returns**: <code>Promise.&lt;Object&gt;</code> - A Promise containing the JSON response.  

| Param | Type | Description |
| --- | --- | --- |
| endpoint | <code>string</code> | The Octyne endpoint to make a request to. |
| options | <code>Object</code> | The options to pass to the fetch function. |

<a name="OctyneApi"></a>

## OctyneApi(url, info) ⇒ [<code>Client</code>](#Client)
A function to initialise an Octyne API {Client}.
Requires either a username/password pair or a token.

**Kind**: global function  
**Returns**: [<code>Client</code>](#Client) - Returns an Octyne API {Client}.  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>String</code> | The URL to the Octyne instance. |
| info | <code>Object</code> | An object containing either a username/password pair or an Octyne token. |
| [info.username] | <code>String</code> | A string containing the username to log into Octyne with. |
| [info.password] | <code>String</code> | A string containing the password to log into Octyne with. |
| [info.token] | <code>String</code> | A string containing the token to authenticate to Octyne with. |

