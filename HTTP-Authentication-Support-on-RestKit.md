HTTP Authentication is the simplest method to implement, especially if you are creating your own REST service. [RestKit supports](http://groups.google.com/group/restkit/browse_thread/thread/e8e99ff4b10c1385) HTTP AUTH digest and other flavors supported by NSURLConnection. For other authentication standards, see [[OAuth Support on RestKit]].

# Usage
[RKClient clientWithBaseURL:@"http://example.com/api/" username:@"bob" password:@"s3cr3t"];

## Troubleshooting
* Make sure you have the Auth Digest module installed in your webserver. This is often not installed on hosted servers. For Apache, you can test this with 'httpd -M' on the command line, and look for 'auth_digest_module'

