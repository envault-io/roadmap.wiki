1. Create a service role and generate an access key
2. Create a timelapse node
3. Ensure the service role has `create` permission on the timelapse node.
4. Send A `PUT` request to the `/timelapse/<timelapse-id>/image` endpoint.

   **Request** This endpoint accepts HTTP multipart/form-data requests with the following fields.  
     - datetime. in one of the following formats. 
       * [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format (i.e. "2000-01-01T00:00:00Z")
       * [RFC 2822 Date time](https://tools.ietf.org/html/rfc2822#section-3.3) (i.e "Fri, 10 Mar 2023 05:35:58 GMT")
       * Unix Epoch in milliseconds (i.e. 628021800000)
     - file. the image being upload

   **Bearer Authorization** To authenticate, a Authorization HTTP Header must be included in the request
   ```Authorziation: Bearer <access-key>``` where the access-key is the role access key obtained in step 1.

   **Example**
   ```bash
   curl -v -F "datetime=2000-01-01T00:00:00.000Z" -F image=./image.jpeg -H "Authorization: Bearer <access_key>"\
        https://demo.envault.io/timelapse/de189173-2a22-4222-b420-310fd24a1cfa/image
   ```
   With the -v verbose flag, curl will echo the raw http request as below,
   ```http
   POST /timelapse/de189173-2a22-4222-b420-310fd24a1cfa/image HTTP/1.1
   Host: demo.envault.io
   User-Agent: curl/7.68.0
   Accept: */*
   Authorization: Bearer <access_key>
   Content-Length: 5029
   Content-Type: multipart/form-data; boundary=------------------------a208d15d5de6f845
   Expect: 100-continue
   
   --------------------------a208d15d5de6f845
   Content-Disposition: form-data; name="datetime"
   
   2000-01-01T00:00:00.000Z
   --------------------------a208d15d5de6f845
   Content-Disposition: form-data; name="file"; filename="download.jpeg"
   Content-Type: image/jpeg
   
   ����JFIF���<more binary data>
   --------------------------a208d15d5de6f845--
   ```

