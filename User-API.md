---
title: rc_app_api v1.0
language_tabs:
  - shell: Shell
  - http: HTTP
  - javascript: JavaScript
  - ruby: Ruby
  - python: Python
  - php: PHP
  - java: Java
  - go: Go
toc_footers: []
includes: []
search: true
highlight_theme: darkula
headingLevel: 2

---

<!-- Generator: Widdershins v4.0.1 -->

<h1 id="rc_app_api">rc_app_api v1.0</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

Base URLs:

* <a href="[url]/api/apps">[url]/api/apps</a>

# Authentication

* API Key (API Key - 1)
    - Parameter Name: **X-User-Id**, in: header. 

* API Key (API Key - 2)
    - Parameter Name: **X-Auth-Token**, in: header. 

<h1 id="rc_app_api-app">app</h1>

## get-id-settings-settingId-'

<a id="opIdget-id-settings-settingId-'"></a>

> Code samples

```shell
# You can also use wget
curl -X GET [url]/api/apps/{id}/settings/{setting-id} \
  -H 'Accept: application/json'

```

```http
GET [url]/api/apps/{id}/settings/{setting-id} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('[url]/api/apps/{id}/settings/{setting-id}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '[url]/api/apps/{id}/settings/{setting-id}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('[url]/api/apps/{id}/settings/{setting-id}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','[url]/api/apps/{id}/settings/{setting-id}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("[url]/api/apps/{id}/settings/{setting-id}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "[url]/api/apps/{id}/settings/{setting-id}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /{id}/settings/{setting-id}`

*getSetting*

Returns and Updates the value of Setting with the specified setting-id on the App with the specified id

--- FOR setting-id === 'agents'---

This setting-id returns the setting object handling all agent settings. The property "value" of the object is a JSON file with a list of agents containing agent settings.

<h3 id="get-id-settings-settingid-'-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|Id of the App.|
|setting-id|path|string|true|Id of the target Setting.|

> Example responses

> OK

```json
{
  "setting": {
    "id": "log_level",
    "public": true,
    "type": "select",
    "packageValue": "0",
    "value": "2",
    "values": [
      {
        "key": "0",
        "i18nLabel": "0_Errors_Only"
      },
      {
        "key": "1",
        "i18nLabel": "1_Errors_and_Information"
      },
      {
        "key": "2",
        "i18nLabel": "2_Erros_Information_and_Debug"
      }
    ],
    "i18nLabel": "dialogflow_log_level",
    "i18nDescription": "dialogflow_log_level_description",
    "required": false,
    "createdAt": "2021-11-29T17:46:17.363Z",
    "updatedAt": "2021-11-30T14:15:07.345Z"
  },
  "success": true
}
```

```json
{
  "setting": {
    "id": "agents",
    "public": true,
    "type": "multiCode",
    "packageValue": "[\n\t{\n\t\t\"omnichannel_agent\": {\n\t\t\t\"project_id\": \"\",\n\t\t\t\"client_email\": \"\",\n\t\t\t\"agent_id\": \"\",\n\t\t\t\"agent_region\": \"\",\n\t\t\t\"agent_default_language\": \"EN\",\n\t\t\t\"environment_id\": \"\",\n\t\t\t\"private_key\": \"\",\n\t\t\t\"agent_version\": \"\",\n\t\t\t\"fallback_responses_limit\": 3,\n\t\t\t\"fallback_target_department\": \"Viasat Customer Support\",\n\t\t\t\"handover_message\": \"Connecting you with a live agent\",\n\t\t\t\"no_agents_for_handover_message\": \"\",\n\t\t\t\"service_unavailable_message\": \"There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.\",\n\t\t\t\"close_chat_message\": \"Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.\",\n\t\t\t\"hide_quickreplies\": true,\n\t\t\t\"enable_chat_closed_by_visitor_event\": true,\n\t\t\t\"chat_closed_by_visitor_event\": \"end_live_chat\",\n\t\t\t\"enable_welcome_message\": true,\n\t\t\t\"welcome_message\": \"Hi there! I am a virtual assistant, designed to answer questions about your service.\",\n\t\t\t\"welcome_intent_on_start\": true,\n\t\t\t\"enable_customer_timeout\": false,\n\t\t\t\"customer_timeout_time\": 240,\n\t\t\t\"customer_timeout_warning_time\": 180,\n\t\t\t\"customer_timeout_warning_message\": \"Are you still there? Please send a message within %t or this chat will time out.\",\n\t\t\t\"session_maintenance_interval\": \"5 minutes\",\n\t\t\t\"session_maintenance_event_name\": \"session_maintenance\"\n\t\t}\n\t}\n]",
    "i18nLabel": "dialogflow_bot_list_config",
    "i18nDescription": "dialogflow_bot_list_config_description",
    "required": true,
    "createdAt": "2021-11-30T14:34:36.178Z",
    "updatedAt": "2021-12-06T13:00:12.629Z",
    "value": "[\n\t{\n\t\t\"omnichannel_agent\": {\n\t\t\t\"project_id\": \"\",\n\t\t\t\"client_email\": \"\",\n\t\t\t\"agent_id\": \"\",\n\t\t\t\"agent_region\": \"\",\n\t\t\t\"agent_default_language\": \"EN\",\n\t\t\t\"environment_id\": \"\",\n\t\t\t\"private_key\": \"\",\n\t\t\t\"agent_version\": \"\",\n\t\t\t\"fallback_responses_limit\": 3,\n\t\t\t\"fallback_target_department\": \"Viasat Customer Support\",\n\t\t\t\"handover_message\": \"Connecting you with a live agent\",\n\t\t\t\"no_agents_for_handover_message\": \"\",\n\t\t\t\"service_unavailable_message\": \"There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.\",\n\t\t\t\"close_chat_message\": \"Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.\",\n\t\t\t\"hide_quickreplies\": true,\n\t\t\t\"enable_chat_closed_by_visitor_event\": true,\n\t\t\t\"chat_closed_by_visitor_event\": \"end_live_chat\",\n\t\t\t\"enable_welcome_message\": true,\n\t\t\t\"welcome_message\": \"Hi there! I am a virtual assistant, designed to answer questions about your service.\",\n\t\t\t\"welcome_intent_on_start\": true,\n\t\t\t\"enable_customer_timeout\": false,\n\t\t\t\"customer_timeout_time\": 240,\n\t\t\t\"customer_timeout_warning_time\": 180,\n\t\t\t\"customer_timeout_warning_message\": \"Are you still there? Please send a message within %t or this chat will time out.\",\n\t\t\t\"session_maintenance_interval\": \"5 minutes\",\n\t\t\t\"session_maintenance_event_name\": \"session_maintenance\"\n\t\t}\n\t},\n\t{\n\t\t\"test_agent\": {\n\t\t\t\"project_id\": \"2\",\n\t\t\t\"client_email\": \"\",\n\t\t\t\"agent_id\": \"\",\n\t\t\t\"agent_region\": \"\",\n\t\t\t\"agent_default_language\": \"EN\",\n\t\t\t\"environment_id\": \"\",\n\t\t\t\"private_key\": \"\",\n\t\t\t\"agent_version\": \"\",\n\t\t\t\"fallback_responses_limit\": 3,\n\t\t\t\"fallback_target_department\": \"Viasat Customer Support\",\n\t\t\t\"handover_message\": \"Connecting you with a live agent\",\n\t\t\t\"no_agents_for_handover_message\": \"\",\n\t\t\t\"service_unavailable_message\": \"There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.\",\n\t\t\t\"close_chat_message\": \"Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.\",\n\t\t\t\"hide_quickreplies\": true,\n\t\t\t\"enable_chat_closed_by_visitor_event\": true,\n\t\t\t\"chat_closed_by_visitor_event\": \"end_live_chat\",\n\t\t\t\"enable_welcome_message\": true,\n\t\t\t\"welcome_message\": \"Hi there! I am a virtual assistant, designed to answer questions about your service.\",\n\t\t\t\"welcome_intent_on_start\": true,\n\t\t\t\"enable_customer_timeout\": false,\n\t\t\t\"customer_timeout_time\": 240,\n\t\t\t\"customer_timeout_warning_time\": 180,\n\t\t\t\"customer_timeout_warning_message\": \"Are you still there? Please send a message within %t or this chat will time out.\",\n\t\t\t\"session_maintenance_interval\": \"5 minutes\",\n\t\t\t\"session_maintenance_event_name\": \"session_maintenance\"\n\t\t}\n\t}\n]"
  },
  "success": true
}
```

> 200 Response

```xml
<?xml version="1.0" encoding="UTF-8" ?>
```

> Not Found

```json
{
  "success": false,
  "error": "No Setting found on the App by the id of: {id}"
}
```

```json
{
  "success": false,
  "error": "No App found by the id of: {id}"
}
```

<h3 id="get-id-settings-settingid-'-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|Inline|

<h3 id="get-id-settings-settingid-'-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» setting|object|true|none|none|
|» success|boolean|true|none|none|

Status Code **404**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None, API Key - 2
</aside>

## post-id-settings-settingId-'

<a id="opIdpost-id-settings-settingId-'"></a>

> Code samples

```shell
# You can also use wget
curl -X POST [url]/api/apps/{id}/settings/{setting-id} \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST [url]/api/apps/{id}/settings/{setting-id} HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "value": "any"
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('[url]/api/apps/{id}/settings/{setting-id}',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '[url]/api/apps/{id}/settings/{setting-id}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('[url]/api/apps/{id}/settings/{setting-id}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','[url]/api/apps/{id}/settings/{setting-id}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("[url]/api/apps/{id}/settings/{setting-id}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "[url]/api/apps/{id}/settings/{setting-id}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /{id}/settings/{setting-id}`

*updateSetting*

--- FOR setting-id === 'agents'---

This setting-id updates the value of the setting object handling all agent settings.

Any update from this endpoint will reset the entire JSON list. It is not recommended in the case only a single agent needs to be updated

> Body parameter

```json
{
  "value": "any"
}
```

<h3 id="post-id-settings-settingid-'-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» value|body|boolean,integer,array,string|true|none|
|id|path|string|true|Id of the App.|
|setting-id|path|string|true|Id of the target Setting.|

> Example responses

> OK

```json
{
  "success": true
}
```

> Bad Request

```json
{
  "success": false,
  "error": "No value in request body"
}
```

> Not Found

```json
{
  "success": false,
  "error": "No Setting found on the App by the id of: {id}"
}
```

```json
{
  "success": false,
  "error": "No App by the id of: {id}"
}
```

<h3 id="post-id-settings-settingid-'-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|Inline|

<h3 id="post-id-settings-settingid-'-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» sucess|boolean|true|none|none|

Status Code **400**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

Status Code **404**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None, API Key - 2
</aside>

## get-id-settings-settingId-agentName'

<a id="opIdget-id-settings-settingId-agentName'"></a>

> Code samples

```shell
# You can also use wget
curl -X GET [url]/api/apps/{id}/settings/{setting-id}/{agent-name} \
  -H 'Accept: application/json'

```

```http
GET [url]/api/apps/{id}/settings/{setting-id}/{agent-name} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("[url]/api/apps/{id}/settings/{setting-id}/{agent-name}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "[url]/api/apps/{id}/settings/{setting-id}/{agent-name}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /{id}/settings/{setting-id}/{agent-name}`

*getAgentConfig*

Returns, adds, updates and deletes agents using an agent-name in the setting with the specified setting-id in App with the specified id.

<h3 id="get-id-settings-settingid-agentname'-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|Id of the App.|
|setting-id|path|string|true|Id of the target Setting.|
|agent-name|path|string|true|Username of the Agent.|

> Example responses

> OK

```json
{
  "agentConfig": {
    "project_id": "2",
    "client_email": "",
    "agent_id": "",
    "agent_region": "",
    "agent_default_language": "EN",
    "environment_id": "",
    "private_key": "",
    "agent_version": "",
    "fallback_responses_limit": 3,
    "fallback_target_department": "Viasat Customer Support",
    "handover_message": "Connecting you with a live agent",
    "no_agents_for_handover_message": "",
    "service_unavailable_message": "There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.",
    "close_chat_message": "Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.",
    "hide_quickreplies": true,
    "enable_chat_closed_by_visitor_event": true,
    "chat_closed_by_visitor_event": "end_live_chat",
    "enable_welcome_message": true,
    "welcome_message": "Hi there! I am a virtual assistant, designed to answer questions about your service.",
    "welcome_intent_on_start": true,
    "enable_customer_timeout": false,
    "customer_timeout_time": 240,
    "customer_timeout_warning_time": 180,
    "customer_timeout_warning_message": "Are you still there? Please send a message within %t or this chat will time out.",
    "session_maintenance_interval": "5 minutes",
    "session_maintenance_event_name": "session_maintenance"
  },
  "success": true
}
```

> Not Found

```json
{
  "success": false,
  "error": "No App found by the id of: {appId}"
}
```

```json
{
  "success": false,
  "error": "No Setting found on the App by the id of: {settingId}"
}
```

```json
{
  "success": false,
  "error": "Error: No agent found with name {agent}"
}
```

<h3 id="get-id-settings-settingid-agentname'-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|Inline|

<h3 id="get-id-settings-settingid-agentname'-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» agentConfig|object|true|none|none|
|»» project_id|string|true|none|none|
|»» client_email|string|true|none|none|
|»» agent_id|string|true|none|none|
|»» agent_region|string|true|none|none|
|»» agent_default_language|string|true|none|none|
|»» environment_id|string|true|none|none|
|»» private_key|string|true|none|none|
|»» agent_version|string|true|none|none|
|»» fallback_responses_limit|number|true|none|none|
|»» fallback_target_department|string|true|none|none|
|»» handover_message|string|true|none|none|
|»» no_agents_for_handover_message|string|true|none|none|
|»» service_unavailable_message|string|true|none|none|
|»» close_chat_message|string|true|none|none|
|»» hide_quickreplies|boolean|true|none|none|
|»» enable_chat_closed_by_visitor_event|boolean|true|none|none|
|»» chat_closed_by_visitor_event|string|true|none|none|
|»» enable_welcome_message|boolean|true|none|none|
|»» welcome_message|string|true|none|none|
|»» welcome_intent_on_start|boolean|true|none|none|
|»» enable_customer_timeout|boolean|true|none|none|
|»» customer_timeout_time|number|true|none|none|
|»» customer_timeout_warning_time|number|true|none|none|
|»» customer_timeout_warning_message|string|true|none|none|
|»» session_maintenance_interval|string|true|none|none|
|»» session_maintenance_event_name|string|true|none|none|
|» success|boolean|true|none|none|

Status Code **404**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None, API Key - 2
</aside>

## post-id-settings-settingId-agentName'

<a id="opIdpost-id-settings-settingId-agentName'"></a>

> Code samples

```shell
# You can also use wget
curl -X POST [url]/api/apps/{id}/settings/{setting-id}/{agent-name} \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
POST [url]/api/apps/{id}/settings/{setting-id}/{agent-name} HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "value": {
    "project_id": "2",
    "client_email": "",
    "agent_id": "",
    "agent_region": "",
    "agent_default_language": "EN",
    "environment_id": "",
    "private_key": "",
    "agent_version": "",
    "fallback_responses_limit": 3,
    "fallback_target_department": "Viasat Customer Support",
    "handover_message": "Connecting you with a live agent",
    "no_agents_for_handover_message": "",
    "service_unavailable_message": "There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.",
    "close_chat_message": "Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.",
    "hide_quickreplies": true,
    "enable_chat_closed_by_visitor_event": true,
    "chat_closed_by_visitor_event": "end_live_chat",
    "enable_welcome_message": true,
    "welcome_message": "Hi there! I am a virtual assistant, designed to answer questions about your service.",
    "welcome_intent_on_start": true,
    "enable_customer_timeout": false,
    "customer_timeout_time": 240,
    "customer_timeout_warning_time": 180,
    "customer_timeout_warning_message": "Are you still there? Please send a message within %t or this chat will time out.",
    "session_maintenance_interval": "5 minutes",
    "session_maintenance_event_name": "session_maintenance"
  }
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
{
  method: 'POST',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.post '[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.post('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('POST','[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("[url]/api/apps/{id}/settings/{setting-id}/{agent-name}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("POST");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("POST", "[url]/api/apps/{id}/settings/{setting-id}/{agent-name}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`POST /{id}/settings/{setting-id}/{agent-name}`

*addAgentConfig*

> Body parameter

```json
{
  "value": {
    "project_id": "2",
    "client_email": "",
    "agent_id": "",
    "agent_region": "",
    "agent_default_language": "EN",
    "environment_id": "",
    "private_key": "",
    "agent_version": "",
    "fallback_responses_limit": 3,
    "fallback_target_department": "Viasat Customer Support",
    "handover_message": "Connecting you with a live agent",
    "no_agents_for_handover_message": "",
    "service_unavailable_message": "There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.",
    "close_chat_message": "Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.",
    "hide_quickreplies": true,
    "enable_chat_closed_by_visitor_event": true,
    "chat_closed_by_visitor_event": "end_live_chat",
    "enable_welcome_message": true,
    "welcome_message": "Hi there! I am a virtual assistant, designed to answer questions about your service.",
    "welcome_intent_on_start": true,
    "enable_customer_timeout": false,
    "customer_timeout_time": 240,
    "customer_timeout_warning_time": 180,
    "customer_timeout_warning_message": "Are you still there? Please send a message within %t or this chat will time out.",
    "session_maintenance_interval": "5 minutes",
    "session_maintenance_event_name": "session_maintenance"
  }
}
```

<h3 id="post-id-settings-settingid-agentname'-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» value|body|object|true|none|
|»» project_id|body|string|true|none|
|»» client_email|body|string|true|none|
|»» agent_id|body|string|true|none|
|»» agent_region|body|string|true|none|
|»» agent_default_language|body|string|true|none|
|»» environment_id|body|string|true|none|
|»» private_key|body|string|true|none|
|»» agent_version|body|string|true|none|
|»» fallback_responses_limit|body|number|true|none|
|»» fallback_target_department|body|string|true|none|
|»» handover_message|body|string|true|none|
|»» no_agents_for_handover_message|body|string|true|none|
|»» service_unavailable_message|body|string|true|none|
|»» close_chat_message|body|string|true|none|
|»» hide_quickreplies|body|boolean|true|none|
|»» enable_chat_closed_by_visitor_event|body|boolean|true|none|
|»» chat_closed_by_visitor_event|body|string|true|none|
|»» enable_welcome_message|body|boolean|true|none|
|»» welcome_message|body|string|true|none|
|»» welcome_intent_on_start|body|boolean|true|none|
|»» enable_customer_timeout|body|boolean|true|none|
|»» customer_timeout_time|body|number|true|none|
|»» customer_timeout_warning_time|body|number|true|none|
|»» customer_timeout_warning_message|body|string|true|none|
|»» session_maintenance_interval|body|string|true|none|
|»» session_maintenance_event_name|body|string|true|none|
|id|path|string|true|Id of the App.|
|setting-id|path|string|true|Id of the target Setting.|
|agent-name|path|string|true|Username of the Agent.|

> Example responses

> OK

```json
{
  "success": true
}
```

> Bad Request

```json
{
  "success": true,
  "error": "No value in request body"
}
```

> Not Found

```json
{
  "success": false,
  "error": "No App found by the id of: {appId}"
}
```

```json
{
  "success": false,
  "error": "No Setting found on the App by the id of: {settingId}"
}
```

```json
{
  "success": false,
  "error": "No Agent found with the name: {agent}"
}
```

> 404 Response

```xml
<?xml version="1.0" encoding="UTF-8" ?>
```

<h3 id="post-id-settings-settingid-agentname'-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|Inline|

<h3 id="post-id-settings-settingid-agentname'-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|

Status Code **400**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

Status Code **404**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None, API Key - 2
</aside>

## put-id-settings-settingId-agentName'

<a id="opIdput-id-settings-settingId-agentName'"></a>

> Code samples

```shell
# You can also use wget
curl -X PUT [url]/api/apps/{id}/settings/{setting-id}/{agent-name} \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

```

```http
PUT [url]/api/apps/{id}/settings/{setting-id}/{agent-name} HTTP/1.1

Content-Type: application/json
Accept: application/json

```

```javascript
const inputBody = '{
  "value": {
    "project_id": "2",
    "client_email": "",
    "agent_id": "",
    "agent_region": "",
    "agent_default_language": "EN",
    "environment_id": "",
    "private_key": "",
    "agent_version": "",
    "fallback_responses_limit": 3,
    "fallback_target_department": "Viasat Customer Support",
    "handover_message": "Connecting you with a live agent",
    "no_agents_for_handover_message": "",
    "service_unavailable_message": "There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.",
    "close_chat_message": "Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.",
    "hide_quickreplies": true,
    "enable_chat_closed_by_visitor_event": true,
    "chat_closed_by_visitor_event": "end_live_chat",
    "enable_welcome_message": true,
    "welcome_message": "Hi there! I am a virtual assistant, designed to answer questions about your service.",
    "welcome_intent_on_start": true,
    "enable_customer_timeout": false,
    "customer_timeout_time": 240,
    "customer_timeout_warning_time": 180,
    "customer_timeout_warning_message": "Are you still there? Please send a message within %t or this chat will time out.",
    "session_maintenance_interval": "5 minutes",
    "session_maintenance_event_name": "session_maintenance"
  }
}';
const headers = {
  'Content-Type':'application/json',
  'Accept':'application/json'
};

fetch('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
{
  method: 'PUT',
  body: inputBody,
  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Content-Type' => 'application/json',
  'Accept' => 'application/json'
}

result = RestClient.put '[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Content-Type': 'application/json',
  'Accept': 'application/json'
}

r = requests.put('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Content-Type' => 'application/json',
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('PUT','[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("[url]/api/apps/{id}/settings/{setting-id}/{agent-name}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("PUT");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Content-Type": []string{"application/json"},
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("PUT", "[url]/api/apps/{id}/settings/{setting-id}/{agent-name}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`PUT /{id}/settings/{setting-id}/{agent-name}`

*updateAgentConfig*

> Body parameter

```json
{
  "value": {
    "project_id": "2",
    "client_email": "",
    "agent_id": "",
    "agent_region": "",
    "agent_default_language": "EN",
    "environment_id": "",
    "private_key": "",
    "agent_version": "",
    "fallback_responses_limit": 3,
    "fallback_target_department": "Viasat Customer Support",
    "handover_message": "Connecting you with a live agent",
    "no_agents_for_handover_message": "",
    "service_unavailable_message": "There are no agents currently available. Our Customer Care team is available by phone 24/7 at 1-855-463-9333.",
    "close_chat_message": "Thanks for contacting Viasat Customer Care. We appreciate your business. Please close this window to end your chat session.",
    "hide_quickreplies": true,
    "enable_chat_closed_by_visitor_event": true,
    "chat_closed_by_visitor_event": "end_live_chat",
    "enable_welcome_message": true,
    "welcome_message": "Hi there! I am a virtual assistant, designed to answer questions about your service.",
    "welcome_intent_on_start": true,
    "enable_customer_timeout": false,
    "customer_timeout_time": 240,
    "customer_timeout_warning_time": 180,
    "customer_timeout_warning_message": "Are you still there? Please send a message within %t or this chat will time out.",
    "session_maintenance_interval": "5 minutes",
    "session_maintenance_event_name": "session_maintenance"
  }
}
```

<h3 id="put-id-settings-settingid-agentname'-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|object|false|none|
|» value|body|object|true|none|
|»» project_id|body|string|true|none|
|»» client_email|body|string|true|none|
|»» agent_id|body|string|true|none|
|»» agent_region|body|string|true|none|
|»» agent_default_language|body|string|true|none|
|»» environment_id|body|string|true|none|
|»» private_key|body|string|true|none|
|»» agent_version|body|string|true|none|
|»» fallback_responses_limit|body|number|true|none|
|»» fallback_target_department|body|string|true|none|
|»» handover_message|body|string|true|none|
|»» no_agents_for_handover_message|body|string|true|none|
|»» service_unavailable_message|body|string|true|none|
|»» close_chat_message|body|string|true|none|
|»» hide_quickreplies|body|boolean|true|none|
|»» enable_chat_closed_by_visitor_event|body|boolean|true|none|
|»» chat_closed_by_visitor_event|body|string|true|none|
|»» enable_welcome_message|body|boolean|true|none|
|»» welcome_message|body|string|true|none|
|»» welcome_intent_on_start|body|boolean|true|none|
|»» enable_customer_timeout|body|boolean|true|none|
|»» customer_timeout_time|body|number|true|none|
|»» customer_timeout_warning_time|body|number|true|none|
|»» customer_timeout_warning_message|body|string|true|none|
|»» session_maintenance_interval|body|string|true|none|
|»» session_maintenance_event_name|body|string|true|none|
|id|path|string|true|Id of the App.|
|setting-id|path|string|true|Id of the target Setting.|
|agent-name|path|string|true|Username of the Agent.|

> Example responses

> OK

```json
{
  "sucess": true
}
```

> Bad Request

```json
{
  "success": false,
  "error": "No value in request body"
}
```

> Not Found

```json
{
  "success": false,
  "error": "No App found by the id of: {appId}"
}
```

```json
{
  "success": false,
  "error": "No Setting found on the App by the id of: {settingId}"
}
```

```json
{
  "success": false,
  "error": "No Agent found with the name: {agent}"
}
```

<h3 id="put-id-settings-settingid-agentname'-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Bad Request|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|Inline|

<h3 id="put-id-settings-settingid-agentname'-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» sucess|boolean|true|none|none|

Status Code **400**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

Status Code **404**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None, API Key - 2
</aside>

## delete-id-settings-settingId-agentName'

<a id="opIddelete-id-settings-settingId-agentName'"></a>

> Code samples

```shell
# You can also use wget
curl -X DELETE [url]/api/apps/{id}/settings/{setting-id}/{agent-name} \
  -H 'Accept: application/json'

```

```http
DELETE [url]/api/apps/{id}/settings/{setting-id}/{agent-name} HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
{
  method: 'DELETE',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.delete '[url]/api/apps/{id}/settings/{setting-id}/{agent-name}',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.delete('[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('DELETE','[url]/api/apps/{id}/settings/{setting-id}/{agent-name}', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("[url]/api/apps/{id}/settings/{setting-id}/{agent-name}");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("DELETE");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("DELETE", "[url]/api/apps/{id}/settings/{setting-id}/{agent-name}", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`DELETE /{id}/settings/{setting-id}/{agent-name}`

*deleteAgentConfig*

<h3 id="delete-id-settings-settingid-agentname'-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|path|string|true|Id of the App.|
|setting-id|path|string|true|Id of the target Setting.|
|agent-name|path|string|true|Username of the Agent.|

> Example responses

> OK

```json
{
  "success": true
}
```

> Not Found

```json
{
  "success": false,
  "error": "No App found by the id of: {appId}"
}
```

```json
{
  "success": false,
  "error": "No Setting found on the App by the id of: {settingId}"
}
```

```json
{
  "success": false,
  "error": "No Agent found with the name: {agent}"
}
```

<h3 id="delete-id-settings-settingid-agentname'-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|Not Found|Inline|

<h3 id="delete-id-settings-settingid-agentname'-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|

Status Code **404**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» success|boolean|true|none|none|
|» error|string|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None, API Key - 2
</aside>

<h1 id="rc_app_api-apps">apps</h1>

## get-''

<a id="opIdget-''"></a>

> Code samples

```shell
# You can also use wget
curl -X GET [url]/api/apps/'' \
  -H 'Accept: application/json'

```

```http
GET [url]/api/apps/'' HTTP/1.1

Accept: application/json

```

```javascript

const headers = {
  'Accept':'application/json'
};

fetch('[url]/api/apps/''',
{
  method: 'GET',

  headers: headers
})
.then(function(res) {
    return res.json();
}).then(function(body) {
    console.log(body);
});

```

```ruby
require 'rest-client'
require 'json'

headers = {
  'Accept' => 'application/json'
}

result = RestClient.get '[url]/api/apps/''',
  params: {
  }, headers: headers

p JSON.parse(result)

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('[url]/api/apps/''', headers = headers)

print(r.json())

```

```php
<?php

require 'vendor/autoload.php';

$headers = array(
    'Accept' => 'application/json',
);

$client = new \GuzzleHttp\Client();

// Define array of request body.
$request_body = array();

try {
    $response = $client->request('GET','[url]/api/apps/''', array(
        'headers' => $headers,
        'json' => $request_body,
       )
    );
    print_r($response->getBody()->getContents());
 }
 catch (\GuzzleHttp\Exception\BadResponseException $e) {
    // handle exception or api errors.
    print_r($e->getMessage());
 }

 // ...

```

```java
URL obj = new URL("[url]/api/apps/''");
HttpURLConnection con = (HttpURLConnection) obj.openConnection();
con.setRequestMethod("GET");
int responseCode = con.getResponseCode();
BufferedReader in = new BufferedReader(
    new InputStreamReader(con.getInputStream()));
String inputLine;
StringBuffer response = new StringBuffer();
while ((inputLine = in.readLine()) != null) {
    response.append(inputLine);
}
in.close();
System.out.println(response.toString());

```

```go
package main

import (
       "bytes"
       "net/http"
)

func main() {

    headers := map[string][]string{
        "Accept": []string{"application/json"},
    }

    data := bytes.NewBuffer([]byte{jsonReq})
    req, err := http.NewRequest("GET", "[url]/api/apps/''", data)
    req.Header = headers

    client := &http.Client{}
    resp, err := client.Do(req)
    // ...
}

```

`GET /''`

*getApps*

This endpoint returns apps, either installed in this instance of RC, or marketplace apps.

<h3 id="get-''-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|marketplace|query|string|false|[Pre-existing] Gets all apps from the Marketplace|
|categories|query|string|false|[Pre-existing] Gets all categories from the Marketplace|
|appName|query|string|false|IF (value === '') Gets name and id of all apps ELSE Gets name and id of the app with the same name as the value|

> Example responses

> OK

```json
{
  "apps": [
    {
      "id": "0d3ac5b3-dd0b-43d3-924a-5a7433902589",
      "version": "1.0.0",
      "requiredApiVersion": "^1.17.0",
      "iconFile": "icon.png",
      "author": {
        "name": "Rocket.Chat",
        "homepage": "https://github.com/RocketChat/Apps.Salesforce.LiveAgent",
        "support": "https://github.com/RocketChat/Apps.Salesforce.LiveAgent/issues"
      },
      "name": "Saleforce Live Agent Integration",
      "nameSlug": "salesforce-live-agent-integration",
      "classFile": "SalesforceLiveAgentApp.js",
      "description": "Integration between Rocket.Chat and the Salesforce Live Agent (Chat). Please refer our Github repository for setup instructions.",
      "implements": [
        "IPostMessageSent",
        "IPostLivechatAgentAssigned",
        "IPostLivechatAgentUnassigned",
        "IPostLivechatRoomClosed",
        "IRoomUserTyping",
        "IUIKitLivechatInteractionHandler"
      ],
      "commitHash": "947b904c7e5fe7512fb0d7df174a2ffc0ee02397",
      "iconFileContent": "",
      "updatedAt": "2021-11-04T15:00:22.622Z",
      "status": "auto_enabled",
      "languages": {}
    },
    {
      "id": "21b7d3ba-031b-41d9-8ff2-fbbfa081ae90",
      "version": "1.2.3",
      "requiredApiVersion": "^1.17.0",
      "iconFile": "icon.png",
      "author": {
        "name": "Rocket.Chat",
        "homepage": "https://rocket.chat/",
        "support": "support@rocket.chat"
      },
      "name": "Dialogflow",
      "nameSlug": "dialogflow",
      "classFile": "DialogflowApp.js",
      "description": "Integration between Rocket.Chat and the Dialogflow Chatbot platform",
      "implements": [
        "IPostMessageSent",
        "IPostLivechatAgentAssigned",
        "IPostLivechatAgentUnassigned",
        "IPostLivechatRoomClosed",
        "IUIKitLivechatInteractionHandler"
      ],
      "commitHash": "10677db664589b7bc9bc244f9aa186c5923cb2ae",
      "iconFileContent": "",
      "status": "auto_enabled",
      "languages": {
        "en": {
          "dialogflow_bot_list_config": "Dialogflow Agent Configuration List",
          "dialogflow_bot_list_config_description": "An object containing the Omnichannel bots and the configurations necessary to reach the corresponsind DF agent endpont",
          "dialogflow_log_level_description": "Redeploying app or restarting server is required to apply changes"
        }
      }
    }
  ],
  "success": true
}
```

```json
{
  "Saleforce Live Agent Integration": "0d3ac5b3-dd0b-43d3-924a-5a7433902589",
  "Dialogflow": "21b7d3ba-031b-41d9-8ff2-fbbfa081ae90",
  "success": true
}
```

```json
{
  "Dialogflow": "21b7d3ba-031b-41d9-8ff2-fbbfa081ae90",
  "success": true
}
```

<h3 id="get-''-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|Inline|

<h3 id="get-''-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» apps|[any]|true|none|none|
|»» id|string|true|none|none|
|»» version|string|true|none|none|
|»» requiredApiVersion|string|true|none|none|
|»» iconFile|string|true|none|none|
|»» author|object|false|none|none|
|»»» name|string|true|none|none|
|»»» homepage|string|true|none|none|
|»»» support|string|true|none|none|
|»» name|string|true|none|none|
|»» nameSlug|string|true|none|none|
|»» classFile|string|true|none|none|
|»» description|string|true|none|none|
|»» implements|[any]|false|none|none|
|»» commitHash|string|true|none|none|
|»» iconFileContent|string|true|none|none|
|»» updatedAt|string|true|none|none|
|»» status|string|true|none|none|
|»» languages|object|false|none|none|
|» success|boolean|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None, API Key - 2
</aside>

# Schemas

<h2 id="tocS_User">User</h2>
<!-- backwards compatibility -->
<a id="schemauser"></a>
<a id="schema_User"></a>
<a id="tocSuser"></a>
<a id="tocsuser"></a>

```json
{
  "id": 142,
  "firstName": "Alice",
  "lastName": "Smith",
  "email": "alice.smith@gmail.com",
  "dateOfBirth": "1997-10-31",
  "emailVerified": true,
  "signUpDate": "2019-08-24"
}

```

User

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|id|integer|true|none|Unique identifier for the given user.|
|firstName|string|true|none|none|
|lastName|string|true|none|none|
|email|string(email)|true|none|none|
|dateOfBirth|string(date)|false|none|none|
|emailVerified|boolean|true|none|Set to true if the user's email has been verified.|
|createDate|string(date)|false|none|The date that the user was created.|

