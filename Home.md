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
> The SDK is [Strong Named](https://www.codeproject.com%2FArticles%2F8874%2FStrong-Names-Explained), this means that the SDK's DLL is signed and you may verify its authenticity using the following Public Key:  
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

Alternatively and recommended best practice is to sign requests using a [bearer token with your Private key](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4eb8307555d24988a5a3c542b65ccf77.html), and not passing a secret.  

## Logging the User In  

The first interaction with the Gigya Service must always be logging in (or registering a new user). If the user is not logged in, you can not access their stored data or social profiles. Sending requests requires an identified Gigya user (the identification of whom is performed using the UID parameter) with an active session. A user session is created when a user logs in (or successfully registers) via the Gigya service. Login users through your client application using our Web SDK methods: [socialize.login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4176b0ef70b21014bbc5a10ce4041860.html), [socialize.notifyLogin](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41773d6170b21014bbc5a10ce4041860.html), or using our ready made [Login Add-on](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417916f470b21014bbc5a10ce4041860.html).  

$${\color{red}MISSING-IMAGE :}$$ https://help.sap.com/doc/8b8d6fffe113457094a17701f63e3d6a/SHIP/en-US/loio40bb473870b21014bbc5a10ce4041860_LowRes.gif  

To learn more about the login process, see [Social Login](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4172d0a670b21014bbc5a10ce4041860.html).  

## Sending a Request  

After you have logged in the user, you may use the [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ class to access the user profile and perform various activities. This is implemented using GSRequest's [Send](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ method. The following code sends a request to retrieve the current user's stored data:  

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

### Step 1: Defining the request  

Create a [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ instance:  

``` csharp  
string method = "accounts.getAccountInfo";  
GSRequest request = new GSRequest(apiKey, secretKey, method, null, true, userKey);  
```  

The parameters of the [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ constructor are:  

1. apiKey  
2. secretKey (which is the application secret)  
3. method  (the api method you are calling)
4. the parameters of the request (we will add these in a following step using SetParam)
5. useHTTPS (whether the request should use HTTPS to make requests. This is true by default and SAP Customer Data Cloud has deprecated support for not using HTTPS, so this should always be **true**).  
6. userKey (The application key that corresponds to the secretKey provided).  

### Step 2: Adding parameters  

After creating the [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ object, use the setParam method to add parameters to the request:  

``` csharp  
request.SetParam("param1", "value1");  
request.SetParam("param2", "value2");  
request.SetParam("param3", "value3");  
...  
```  

When a parameter is a complex object, use the [GSObject](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146683370b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ class. See example in the Appendix below.  

#### Note:  
> In the [REST API reference](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41735f5270b21014bbc5a10ce4041860.html) you can find a list of all available Gigya API methods and the list of parameters for each method.  

### Step 3: Sending the request  

Execute GSRequest's [Send](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ method:  

``` csharp  
GSResponse response = request.Send();  
```  

The method returns a [GSResponse](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146db6570b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ object, which is handled in the next step.  

#### Note  
>By default, requests to Gigya APIs are sent using the "us1.gigya.com" domain. If your site has been set up to use another of Gigya's data centers, you must to specify that the request should be sent to that specific data center by adding the following line of code before calling the Send method:  
> ``` csharp  
request.APIDomain = "<Data_Center>";  
```  
> If you are not sure of your site's data center, see [Finding Your Data Center](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41573b6370b21014bbc5a10ce4041860.html).  
> See the [GSRequest](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4146a1b770b21014bbc5a10ce4041860.html) $${\color{red}<- UPDATE-LINK-AFTER-MOVING-REFERENCES}$$ documentation for more information.  






