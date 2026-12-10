
**Request**

~~~
POST [base]/$submit-attachment
~~~

**Request Headers**

~~~
Accept: application/fhir+json
Content-Type: application/fhir+json
...(other headers)
~~~

**Request Body**

~~~
{% include_relative Parameters-cdex-parameters-example1.json %}
~~~

**Response Headers**

~~~
HTTP/1.1 200 OK
Server: nginx/1.14.0 (Ubuntu)
Date: Fri, 23 Oct 2020 04:54:56 GMT
Content-Type: application/fhir+json;charset=utf-8
...(other headers)
~~~

**Response Body**

~~~
{% include_relative OperationOutcome-cdex-operationoutcome-inline-example1.json %}
~~~

##### Rendered Documents

<div>
<img src="operative-note.png" class="img-responsive" alt="Operative Note (4 pages)" width="640"/>
</div>
