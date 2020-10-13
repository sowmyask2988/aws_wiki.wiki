* Fast content delivery Network(CDN) service that securely delivers data, videos, application & APi to customers globally with low latency, high transfer speed.
* Create a web distribution if you want to:
  * Speed up distribution of static and dynamic content, for example, .html, .css, .php, and graphics files.
  * Distribute media files using HTTP or HTTPS.
  * Add, update, or delete objects, and submit data from web forms.
  * Use live streaming to stream an event in real time.
* Lambda@Edge => Using Lambda@Edge can help you configure your CloudFront distribution to serve private content from your own custom origin, as an option to using signed URLs or signed cookies. You can use several techniques to restrict access to your origin exclusively to CloudFront, including using whitelisting CloudFront IPs in your firewall and using a custom header to carry a shared secret. 
* Invalidating objects removes them from CloudFront edge caches. A faster and less expensive method is to use versioned object or directory names.
* If you need to prevent users in selected countries from accessing your content, you can specify either a whitelist (countries where they can access your content) or a blacklist (countries where they cannot)
* cache hit => When the content is available in edge location
* cache miss => When the content is not available in edge location and content is served from Origin 

***
* SSL/TLS encryption(ACM)
* Global network of edge location
* HTTP 403 forbidden
* custom error message is supported
* Cloudfront doesn't cache the responses to PUT, POST, DELETE, PATCH requests
* **Field level encryption** is a feature of cloudfront that allows to securely upload user submitted data such as credit card number to your origin servers
* Query string whitelisting feature
* Max size of file is 20GB
* Clodfront Events => Functions will trigger automatically in response to viewer request, viewer response, origin request, origin response