## Description  

sed for passing parameters, for example when issuing requests or receiving response data. The object holds [key, value] pairs. The key represents a parameter name (type String) and the value may be one of the following types:  

- string  
- Boolean  
- int  
- long  
- double  
- GSObject  
- [GSArray](https://github.com/SAP/gigya-dotnet-sdk/wiki/%E2%80%90-Class-GSArray)  



## Constructors  

| Constructor | Description |  
|:-----|:-----|  
| GSObject() | The default constructor. |  
| GSObject(string json) | Construct a GSObject from a JSON string. Throws an Exception if unable to parse the JSON string. |  




## Methods  

| Return  | Method  | Description |  
|:-----|:-----|:-----|  
| void  | Clear()  | Removes all of the entries from this object. The object will be empty after this call returns. |  
| GSObject  | Clone()  | Creates and returns a deep copy of this object. |  
| bool  | ContainsKey(string key)  | Returns true if this object contains mapping for the specified key. |  
| int  | GetInt(string key)  | Methods for retrieving value by key.For the methods without defaultValue, the method throws GSKeyNotFoundException, if the key is not found. |  
| int  | GetInt(string key,int defaultValue)  |            |  
| long  | GetLong(string key)  |            |  
| long  | GetLong(string key,long defaultValue)  |            |  
| double  | GetDouble(string key)  |            |  
| double  | GetDouble(string key,double defaultValue)  |            |  
| bool  | GetBool(string key)  |            |  
| bool  | GetBool(string key,bool defaultValue)  |            |  
| string  | GetString(string key)  |            |  
| string  | GetString(string key,string defaultValue)  |            |  
| GSObject  | GetObject(string key)  |            |  
| GSObject  | GetObject(string key,GSObject defaultValue)  |            |  
| GSArray  | GetArray(string key)  |            |  
| GSArray  | GetArray(string key,GSArray defaultValue)  |            |  
| SortedDictionary.KeyCollection  | GetKeys()  | Returns a strings array of all the keys in this object. |  
| void  | ParseQuerystring(string qs)  | Parses parameters from a query string into this object. |  
| void  | ParseURL(string url)  | Parses parameters from a URL string into this object. |  
| GSObject  | Put(string key, string value)  | Methods for adding a [key, value] pair to this object. If the object previously contained a mapping for the key, the old value is replaced by the specified value. |  
| GSObject  | Put(string key, int value)  |            |  
| GSObject  | Put(string key, long value)  |            |  
| GSObject  | Put(string key, bool value)  |            |  
| GSObject  | Put(string key, double value)  |            |  
| GSObject  | Put(string key,GSObject value)  |            |  
| GSObject  | Put(string key,GSArray value)  |            |  
| void  | Remove(string key)  | Removes the key (and its corresponding value) from this object. This method does nothing if the key is not in this object. |  
| string  | ToJsonString()  | Returns this object's content as a JSON string. |  
| string  | ToString()  | Returns this object's content as a JSON string. |  





## end 

