# Example code for squirrel script

```squirrel
local request = ::SqHTTP.GetRequest();
request.setURL("url here");
request.setTag("tag here");
request.sendGet();

// Event callback
function SqHTTP_onDataReceived(tag, url, statusCode, response)
{
	print("Data received for request with tag " + tag);
}