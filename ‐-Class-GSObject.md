## Description  

test

## Methods  

| Return  | Method  | Description |  
|:-----|:-----|:-----|  
| void  | Clear()  | Removes all of the entries from this object. The object will be empty after this call returns. |  
| GSObject  | Clone()  | Creates and returns a deep copy of this object. |  
| bool  | ContainsKey(string key)  | Returns true if this object contains mapping for the specified key. |  
| int  | GetInt(string key)  | Methods for retrieving value by key.\n\nFor the methods without defaultValue, the method throws GSKeyNotFoundException, if the key is not found. |  
| int  | GetInt(string key,\n\nint defaultValue)  | undefined |  
| long  | GetLong(string key)  | undefined |  
| long  | GetLong(string key,\n\nlong defaultValue)  | undefined |  
| double  | GetDouble(string key)  | undefined |  
| double  | GetDouble(string key,\n\ndouble defaultValue)  | undefined |  
| bool  | GetBool(string key)  | undefined |  
| bool  | GetBool(string key,\n\nbool defaultValue)  | undefined |  
| string  | GetString(string key)  | undefined |  
| string  | GetString(string key,\n\nstring defaultValue)  | undefined |  
| GSObject  | GetObject(string key)  | undefined |  
| GSObject  | GetObject(string key,\n\nGSObject defaultValue)  | undefined |  
| GSArray  | GetArray(string key)  | undefined |  
| GSArray  | GetArray(string key,\n\nGSArray defaultValue)  | undefined |  
| SortedDictionary.KeyCollection  | GetKeys()  | Returns a strings array of all the keys in this object. |  
| void  | ParseQuerystring(string qs)  | Parses parameters from a query string into this object. |  
| void  | ParseURL(string url)  | Parses parameters from a URL string into this object. |  
| GSObject  | Put(string key, string value)  | Methods for adding a [key, value] pair to this object. If the object previously contained a mapping for the key, the old value is replaced by the specified value. |  
| GSObject  | Put(string key, int value)  | undefined |  
| GSObject  | Put(string key, long value)  | undefined |  
| GSObject  | Put(string key, bool value)  | undefined |  
| GSObject  | Put(string key, double value)  | undefined |  
| GSObject  | Put(string key,\n\nGSObject value)  | undefined |  
| GSObject  | Put(string key,\n\nGSArray value)  | undefined |  
| void  | Remove(string key)  | Removes the key (and its corresponding value) from this object. This method does nothing if the key is not in this object. |  
| string  | ToJsonString()  | Returns this object's content as a JSON string. |  
| string  | ToString()  | Returns this object's content as a JSON string. |  

## end 

