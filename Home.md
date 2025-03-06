Welcome to the gigya-dotnet-sdk wiki!

Current Work In Progress

Continue to use the [documentation located here](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41668f3970b21014bbc5a10ce4041860.html) until this message is removed.

======start======

# .NET

The .NET SDK provides a C# interface for the SAP Customer Data Cloud **Gigya API**. The library makes it simple to integrate Gigya services in your .NET project.

This document is a practical step-by-step guide for programmers who wish to integrate the Gigya service into their .NET project. Follow the steps below to get started, and use the [Library Reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4166695b70b21014bbc5a10ce4041860.html) while implementing.

#### Note
> The Gigya SDK requires .NET framework 3.5 or higher.  
> .NET Core is not supported.

#### Important
> The SDK is [Strong Named](https://www.codeproject.com%2FArticles%2F8874%2FStrong-Names-Explained)Information published on non-SAP site, This means that the SDK's DLL is signed and you may verify its authenticity using the following Public Key:  
```
00240000048000009400000006020000002400005253413100040000010001008738459786f4e02712712b00dedf9e80870c71bd67319fe9073c61cd984f409817a307139e3235e7d9891e57aa9d1292b2b3107567610b6f1cae510b8443a0b226e36ad6c7582b71db561be4c71bfb06d0d0d891b70d51d092087718a3dd7afad6cff55ab24ea5bff47eeb3e88a137e44ea2e2c4a77869b73c4f8d1ff4f2acb1 
```

## Library Guide

Follow these steps to integrate this library in your **.NET** application:

1. Download the latest SDK release  
2. Obtain an API Key, Secret key, and Private key from your SAP Customer Data Cloud console.  
3. Include the Gigya SDK namespace in your C# source. Add the following line of code at the beginning of the source files that use the SDK:  
``` dotnet
using Gigya.Socialize.SDK;
```  
4. werewr

