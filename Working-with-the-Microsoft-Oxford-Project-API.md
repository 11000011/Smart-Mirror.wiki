Mostly learnt from [here](https://www.microsoft.com/cognitive-services/en-us/face-api/documentation/Face-API-How-to-Topics/HowtoIdentifyFacesinImage)
# Note
All API calls are demonstrated using `httpie` (for testing from commandline) and ajax (for including into the webpage).

# Initial Steps

Get yourself a subscription key, lets say -> `KEY`

It will be referred to as `KEY` from this point onwards.

In order to identify a face in an image, you need to :

* have a `personGroup` from which to search for matches
* A `personGroup` consists of `persons`
* Each `person` can have `faces`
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
http put "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror" "Ocp-Apim-Subscription-Key: KEY" name="Smart Mirror" userData="Person Group For Smart Mirror"

HTTP/1.1 200 OK
Cache-Control: no-cache
Content-Length: 0
Date: Sat, 28 May 2016 09:30:11 GMT
Expires: -1
Pragma: no-cache
X-AspNet-Version: 4.0.30319
X-Powered-By: ASP.NET
```
^ The above only needs to be run once so it was done directly from the commandline.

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
http post "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/persons" "Ocp-Apim-Subscription-Key: KEY" name="Yash" userData="Team Leader"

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

Example using Ajax:
``` javascript
$.ajax({
    url: "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/persons",
    beforeSend: function(xhrObj) {
      xhrObj.setRequestHeader("Content-Type", "application/json");
      xhrObj.setRequestHeader("Ocp-Apim-Subscription-Key", KEY);
    },
    type: "POST",
    data: "{\"name\": \"" + name + "\",\n\"userData\": \"User\"\n}",
  }).done(function(json) {
    personId = json.personId;
});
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

Example using Ajax:
**Make Blob is a function we found online. It can be found in our code**
``` javascript
$.ajax({
    url: "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/persons",
    beforeSend: function(xhrObj) {
      xhrObj.setRequestHeader("Content-Type", "application/json");
      xhrObj.setRequestHeader("Ocp-Apim-Subscription-Key", KEY);
    },
    type: "POST",
    data: makeblob(canvas.toDataURL())
  }).done(function(json) {
    personId = json.personId;
});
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

Example using Ajax:
``` javascript
$.ajax({
  url: "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/train",
  beforeSend: function(xhrObj) {
    xhrObj.setRequestHeader("Content-Type", "application/json");
    xhrObj.setRequestHeader("Ocp-Apim-Subscription-Key", KEY);
  },
  type: "POST",
})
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
Example using Ajax:
``` javascript
$.ajax({
  url: "https://api.projectoxford.ai/face/v1.0/persongroups/smartmirror/training",
  beforeSend: function(xhrObj) {
    xhrObj.setRequestHeader("Content-Type", "application/json");
    xhrObj.setRequestHeader("Ocp-Apim-Subscription-Key", KEY);
  },
  type: "GET",
}).done(function(json) {
  console.log(json.status);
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

Example using Ajax:
``` javascript
$.ajax({
  url: "https://api.projectoxford.ai/face/v1.0/detect",
  beforeSend: function(xhrObj) {
    // Request headers
    xhrObj.setRequestHeader("Content-Type", "application/octet-stream");
    xhrObj.setRequestHeader("Ocp-Apim-Subscription-Key", KEY);
  },
  type: "POST",
  data: makeblob(canvas.toDataURL()),
  processData: false
})
```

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


For this, what we used to do was detect all faces in the image using the above section and send the
first image detected for identification like this:

``` javascript
 $.ajax({
  url: "https://api.projectoxford.ai/face/v1.0/detect",
  beforeSend: function(xhrObj) {
    // Request headers
    xhrObj.setRequestHeader("Content-Type", "application/octet-stream");
    xhrObj.setRequestHeader("Ocp-Apim-Subscription-Key", Key);
  },
  type: "POST",
  data: makeblob(dataURL),
  processData: false
})
.done(function(json) {
  if (json.length > 0) {
    var faceId = json[0].faceId;
    // Detected a face, send it to the api again for identification
    $.ajax({
      url: "https://api.projectoxford.ai/face/v1.0/identify",
      beforeSend: function(xhrObj) {
        xhrObj.setRequestHeader("Content-Type", "application/json");
        xhrObj.setRequestHeader("Ocp-Apim-Subscription-Key", keys.microsoftKey);
      },
      type: "POST",
      data: "{\"personGroupId\": \"smartmirror\",\n\"faceIds\": [\"" + faceId + "\"],\n\"maxNumOfCandidatesReturned\": 1\n}"
    }).done(function(data) {
      console.log(data);
      if (data[0].candidates.length > 0) {
        var personId = data[0].candidates[0].personId + "";
        // Got a suitable candidate, match it against the list of saved users
        if ( data[0].candidates[0].confidence > 0.55 ) {
          for (i = 0; i < users.length; i++) {
            if(users[i].userId == personId) {
              current_user = users[i];
              console.log(current_user.name + " identified.");
              break;
            }
          }
        }
      } else {
        console.log("No compatible match found");
      }
      console.log("Identifying Finished - Normal finish");
    })
  }
});
```
