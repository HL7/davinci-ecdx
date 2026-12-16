

##### Step 1 - POST Task to Provider endpoint


**Request**

~~~

POST [base]/Task

~~~


{% include request-headers.md %}


**Request Body**


~~~

{% include_relative Task-cdex-task-inline-example6.json %}

~~~


**Response Headers**


~~~

HTTP/1.1 201 Created

Server: CDEX Example Server

Location: http://example.org/FHIR/Task/cdex-task-example7/_history/1

...(other headers)

~~~


##### Step 2 - Poll Task


**Polling Request**

~~~

GET [base]/Task/cdex-task-example7

~~~


{% include request-headers.md %}


{% include response-headers.md %}


**Response Body**


~~~

{% include_relative Task-cdex-task-example7.json %}

~~~


##### Step 3 - Rendered Documents


<div>
<img src="progress-note-sample1.png" class="img-responsive" alt="Sample progress note (2 pages)" width="640"/>
</div>

