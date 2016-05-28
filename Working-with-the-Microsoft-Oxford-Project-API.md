Mostly learnt from [here](https://www.microsoft.com/cognitive-services/en-us/face-api/documentation/Face-API-How-to-Topics/HowtoIdentifyFacesinImage)

# Initial Steps

Get yourself a subscription key, lets say -> `Key`

It will be referred to as `Key` from this point onwards.

In order to identify a face in an image, you need to :  

* have a `personGroup` from which to search for matches
* A `personGroup` consists of `person`s
* Each `person` can have `face`s
* Each `face` has certain properties

# Creating a Person Group

```
Request: `PUT`  
Url    : `https://api.projectoxford.ai/face/v1.0/persongroups/\{GroupId\}`  
Header : `Ocp-Apim-Subscription-Key: KEY`  
```
Body   :  
``` json
{
  "name": "Your Group Name"
  "userData": "Your group data for your own use"
}
```

Example using httpie:
``` bash
http put "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror" "Ocp-Apim-Subscription-Key: something" name="Smart Mirror" userData="Person Group For Smart Mirror"

HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 0
Date: Sat, 28 May 2016 09:30:11 GMT
Expires: -1
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET
```

# Creating a Person in a Person Group

```
Request: `POST`  
Url    : `https://api.projectoxford.ai/face/v1.0/persongroups/\{GroupId\}/persons`  
Header : `Ocp-Apim-Subscription-Key: KEY`  
```
Body   :  
``` json
{
  "name": "Your Person Name"
  "userData": "Your person data for your own use"
}
```

Example using httpie:
``` bash
http put "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/persons" "Ocp-Apim-Subscription-Key: something" name="Yash" userData="Team Leader"

HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 51
Content-Type: application/json; charset=utf-8
Date: Sat, 28 May 2016 09:34:27 GMT
Expires: -1
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET

{
    "personId": "b67d6505-09eb-4c80-8832-ac3aa9a4ade8"
}
```

# Adding faces to a person

```
Request: `POST`  
Url    : `https://api.projectoxford.ai/face/v1.0/persongroups/\{GroupId\}/persons/\{PersonID\}/persistedFaces`  
Header : `Ocp-Apim-Subscription-Key: KEY`  
```
Body   :  
``` json
{
  "url": "URL to the image"
}
```

Example using httpie:
``` bash
http put "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/persons/b67d6505-09eb-4c80-8832-ac3aa9a4ade8/persistedFaces" "Ocp-Apim-Subscription-Key: something" url="Something else"

HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 0
Date: Sat, 28 May 2016 09:30:11 GMT
Expires: -1
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET
```

*Note:* I added 3 such faces to the Person

# Training the personGroup

```
Request: `POST`  
Url    : `https://api.projectoxford.ai/face/v1.0/persongroups/\{GroupId\}/train`  
Header : `Ocp-Apim-Subscription-Key: KEY`  
```
Body   :  
``` json
{
}
```

Example using httpie:
``` bash
http post "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/train" "Ocp-Apim-Subscription-Key: something"

HTTP/1.1 202 Accepted
Cache-Control: no-cache
Content-Length: 0
Date: Sat, 28 May 2016 09:46:34 GMT
Expires: -1
Operation-Location: https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/training
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET
```

# Checking status of training

```
Request: `GET`  
Url    : `https://api.projectoxford.ai/face/v1.0/persongroups/\{GroupId\}/training`  
Header : `Ocp-Apim-Subscription-Key: KEY`  
```
Body   :  
``` json
{
}
```

Example using httpie:
``` bash
http get "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/training" "Ocp-Apim-Subscription-Key: something"

HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 122
Content-Type: application/json; charset=utf-8
Date: Sat, 28 May 2016 09:47:23 GMT
Expires: -1
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET

{
    "createdDateTime": "5/28/2016 9:46:35 AM", 
    "lastActionDateTime": "5/28/2016 9:46:34 AM", 
    "message": null, 
    "status": "succeeded"
}
```

# Doing actual identification
Once training is complete, you can do actual identification

First you need to detect the faces in the image:

## Detecting

```
Request: `POST`  
Url    : `https://api.projectoxford.ai/face/v1.0/detect`  
Header : `Ocp-Apim-Subscription-Key: KEY`  
```
Body   :  
``` json
{
  "url": "something"
}
```
Example using httpie:
``` bash
http post "https://api.projectoxford.ai/face/v1.0/detect" "Ocp-Apim-Subscription-Key: something" url="https://raw.githubusercontent.com/yashsriv/Smart-Mirror/testing/images/yash/2.jpg"

HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 116
Content-Type: application/json; charset=utf-8
Date: Sat, 28 May 2016 09:53:12 GMT
Expires: -1
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET

[
    {
        "faceId": "da3d6d40-8b34-4ef1-91cf-d90301300efe", 
        "faceRectangle": {
            "height": 874, 
            "left": 832, 
            "top": 1375, 
            "width": 874
        }
    }
]
```
You might get more than one faceId if there are more than one people in the image

## Identification

```
Request: `POST`  
Url    : `https://api.projectoxford.ai/face/v1.0/identify`  
Header : `Ocp-Apim-Subscription-Key: KEY`  
```
Body   :  
``` json
{
  "personGroupId="something"
  "faceIds": [
   faceId1,
   faceId2
  ]
  "maxNumOfCandidatesReturned":1
}
```

Example using httpie:
``` bash
http post "https://api.projectoxford.ai/face/v1.0/identify" "Ocp-Apim-Subscription-Key: something" personGroupId="smartmirror" faceIds:='["da3d6d40-8b34-4ef1-91cf-d90301300efe"]' maxNumOfCandidatesReturned=1

HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 135
Content-Type: application/json; charset=utf-8
Date: Sat, 28 May 2016 09:56:29 GMT
Expires: -1
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET

[
    {
        "candidates": [
            {
                "confidence": 1.0, 
                "personId": "b67d6505-09eb-4c80-8832-ac3aa9a4ade8"
            }
        ], 
        "faceId": "da3d6d40-8b34-4ef1-91cf-d90301300efe"
    }
]
```