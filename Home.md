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
``` csharp
using Gigya.Socialize.SDK;
```  
4. Log the user in.  
5. Use Gigya's API - Send Requests.  
6. Incorporate security measures.  

## Obtaining Gigya's API Key and Secret Key  

Making API calls requires an API Key and an Application key and a Secret Key or Private key, which can be obtained from the SAP Customer Data Cloud console under the Administration section. The Secret Key or Private key must be kept secret and never transmitted to an untrusted client or over insecure networks or in a client-side implementation. The API Key, Application key (userKey), and Secret Key are required parameters in each request (further ahead in this document you will find guidance for sending requests).  

Alternatively and recommended best practice is to sign requests using a [bearer token using your Private key](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4eb8307555d24988a5a3c542b65ccf77.html), and not passing a secret.  

## Logging the User In  

The first interaction with the Gigya Service must always be logging in (or registering a new user). If the user is not logged in, you can not access their stored data or social profiles. Sending requests requires an identified Gigya user (the identification of whom is performed using the UID parameter) with an active session. A user session is created when a user logs in (or successfully registers) via the Gigya service. Login users through your client application using our Web SDK methods: [socialize.login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4176b0ef70b21014bbc5a10ce4041860.html), [socialize.notifyLogin](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41773d6170b21014bbc5a10ce4041860.html), or using our ready made [Login Add-on](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417916f470b21014bbc5a10ce4041860.html).  

MISSING IMAGE : https://help.sap.com/doc/8b8d6fffe113457094a17701f63e3d6a/SHIP/en-US/loio40bb473870b21014bbc5a10ce4041860_LowRes.gif  

To learn more about the login process, see [Social Login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4172d0a670b21014bbc5a10ce4041860.html).  

## Sending a Request  

After you have logged in the user, you may use the [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) (**<- UPDATE LINK AFTER MOVING REFERENCES**) class to access the user profile and perform various activities. This is implemented using GSRequest's [Send](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) (**<- UPDATE LINK AFTER MOVING REFERENCES**) method. The following code sends a request to retrieve the current user's stored data:  

``` csharp  
using System;
using Gigya.Socialize.SDK;

class Program {
    static void Main(string[] args)
        {
            const string apiKey = "Enter-Your-API-Key-Here";
            const string secretKey = "Enter-Your-Secret-Key-Here";
            const string userKey = "Enter-Your-User/Application-Key-Here";

            string method = "accounts.getAccountInfo";
            GSRequest request = new GSRequest(apiKey, secretKey, method, null, true, userKey);

            request.SetParam("UID","Enter-A-Valid-UID-Here");
            request.SetParam("include","identities-active,identities-all,identities-global,loginIDs,emails,profile,data, password,lastLoginLocation, regSource,irank,rba,subscriptions,userInfo");
            request.SetParam("extraProfileFields","languages,address,phones, education, honors, publications,  patents, certifications, professionalHeadline, bio, industry, specialties, work, skills, religion, politicalView, interestedIn, relationshipStatus, hometown, favorites, followersCount, followingCount, username, locale, verified, timezone, likes, samlData");

            GSResponse response = request.Send();

            if (response.GetErrorCode() == 0)
                {
                    // Everything's okay
                    GSObject resObj = response.GetData();

                    // Do something with the data
                }
            else
                {
                    Console.WriteLine("Uh-oh, we got the following error:{0}", response.GetLog());
                }
        }
}
```  

## Step 1: Defining the request  

Create a [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) ($${\color{red}**<- UPDATE LINK AFTER MOVING REFERENCES**}$$) instance:  

$${\color{blue}test}$$

