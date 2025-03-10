## Description  

Used for passing Arrays, for example when issuing requests or receiving response data.  

The value may be one of the following types:  

- string  
- Boolean  
- int  
- long  
- double  
- [GSObject](https://github.com/SAP/gigya-dotnet-sdk/wiki/%E2%80%90-Class-GSObject)  
- GSArray  

## Constructors  

| Constructor | Description |  
|:------------|:------------|  
| GSArray()   | Default constructor. |  
| GSArray(string $json) | Construct a GSArray from a JSON string. Throws an Exception if unable to parse the JSON string. |  

## Methods  

| Return      | Method      | Description |  
|:------------|:------------|:------------|  
| void        | Add(string val) | Method for adding a value to this array. |  
| void        | Add(bool val) | Method for adding a value to this array. |  
| void        | Add(int val) | Method for adding a value to this array. |  
| void        | Add(long val) | Method for adding a value to this array. |  
| void        | Add([GSObject](https://github.com/SAP/gigya-dotnet-sdk/wiki/%E2%80%90-Class-GSObject) val) | Method for adding a value to this array. |  
| void        | Add(GSArray val) | Method for adding a value to this array. |  
| void        | Add(double val) | Method for adding a value to this array. |  
| int         | GetInt(int index) | Type specific method for retrieving value by index. |  
| long        | GetLong(int index) | Type specific method for retrieving value by index. |  
| double      | GetDouble(int index) | Type specific method for retrieving value by index. | 
| bool        | GetBool(int index) | Type specific method for retrieving value by index. |  
| string      | GetString(int index) | Type specific method for retrieving value by index. |  
| [GSObject](https://github.com/SAP/gigya-dotnet-sdk/wiki/%E2%80%90-Class-GSObject) | GetObject(int index) | Type specific method for retrieving value by index. |  
| GSArray     | GetArray(int index) |        |  
| int         | Length() | Returns the array's length. |  
| string      | ToString() | Returns the array's content as a JSON string. |  







