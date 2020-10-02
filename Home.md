# JSON from struct:

JSON from struct:
The JSON from Struct node is used is to convert a struct to JSON.

![](https://raw.githubusercontent.com/dirkfist/JsonToStructWiki/master/jsonFromStructTypes1.png)
 
Primitive types string, integer, float, enum (not supported in 4.25 version), and boolean are supported other types are not.

 ![](https://raw.githubusercontent.com/dirkfist/JsonToStructWiki/master/jsonFromStructTypes2.png)

Structs can contain other structs as well as the containers array and map (sets are not supported)
 
![](https://raw.githubusercontent.com/dirkfist/JsonToStructWiki/master/jsonFromStructFilter.png)

A filter may be used to skip fields, convert values to upper or lower case, and produce MD5 hashes from strings.
(All fields will be written to JSON string if no filter is provided.) 

If everything is successful a JSON formatted string is available at the Json pin.   
Failure will execute the Fail pin.

# Struct from JSON:
The Struct from JSON node converts JSON formatted strings to Structs

![](https://raw.githubusercontent.com/dirkfist/JsonToStructWiki/master/StructFromJSON.png)
 
In general:
* When the JSON omits a field that field will be default value (as specified in the struct properties).
* When the JSON contains a field not present in the Struct it will be ignored. 
* If the JSON is not properly formatted it will fail.
* It is an error for the JSON to attempt to set the value of a "SET" field use MAP instead.

JSON from URL:
The JSON from URL node provides web access; it will POST an input string to the given URL and receive any return value.
  
 ![](https://raw.githubusercontent.com/dirkfist/JsonToStructWiki/master/StructFromURL.png)

* JSON will contain the  server response as a string
* If the response is other than 200(OK)  execution will continue on the Fail pin.
* If the connection fails execution will continue on the Fail pin and response string (JSON) will be empty, and 
* This is a Latent node and therefore won't be available from all blueprints.
* In general client code should not use this node, but that functionality is deliberately allowed.




