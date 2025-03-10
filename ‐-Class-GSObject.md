## Description  

test

## Methods  

| Return  | Method  | Description |  
|:-----|:-----|:-----|  
| void  | Clear()  | Removes all of the entries from this object. The object will be empty after this call returns. |  
| GSObject  | Clone()  | Creates and returns a deep copy of this object. |  
| bool  | ContainsKey(string key)  | Returns true if this object contains mapping for the specified key. |  
| int  | GetInt(string key)  | Methods for retrieving value by key.\n\nFor the methods without defaultValue, the method throws GSKeyNotFoundException, if the key is not found. |  
| int  | GetInt(string key,\n\nint defaultValue)  |            |  
| long  | GetLong(string key)  |            |  
| long  | GetLong(string key,\n\nlong defaultValue)  |            |  
| double  | GetDouble(string key)  |            |  
| double  | GetDouble(string key,\n\ndouble defaultValue)  |            |  
| bool  | GetBool(string key)  |            |  
| bool  | GetBool(string key,\n\nbool defaultValue)  |            |  
| string  | GetString(string key)  |            |  
| string  | GetString(string key,\n\nstring defaultValue)  |            |  
| GSObject  | GetObject(string key)  |            |  
| GSObject  | GetObject(string key,\n\nGSObject defaultValue)  |            |  
| GSArray  | GetArray(string key)  |            |  
| GSArray  | GetArray(string key,\n\nGSArray defaultValue)  |            |  
| SortedDictionary.KeyCollection  | GetKeys()  | Returns a strings array of all the keys in this object. |  
| void  | ParseQuerystring(string qs)  | Parses parameters from a query string into this object. |  
| void  | ParseURL(string url)  | Parses parameters from a URL string into this object. |  
| GSObject  | Put(string key, string value)  | Methods for adding a [key, value] pair to this object. If the object previously contained a mapping for the key, the old value is replaced by the specified value. |  
| GSObject  | Put(string key, int value)  |            |  
| GSObject  | Put(string key, long value)  |            |  
| GSObject  | Put(string key, bool value)  |            |  
| GSObject  | Put(string key, double value)  |            |  
| GSObject  | Put(string key,\n\nGSObject value)  |            |  
| GSObject  | Put(string key,\n\nGSArray value)  |            |  
| void  | Remove(string key)  | Removes the key (and its corresponding value) from this object. This method does nothing if the key is not in this object. |  
| string  | ToJsonString()  | Returns this object's content as a JSON string. |  
| string  | ToString()  | Returns this object's content as a JSON string. |  



## end 

