# Example code for squirrel script

```squirrel
local request = ::SqHTTP.GetRequest();
request.setURL("url here");
request.setTag("tag here");
request.sendGet();

// Event callback
function HTTP_OnResponse(tag, url, statusCode, response)
{
	print("Data received for request with tag " + tag);
}