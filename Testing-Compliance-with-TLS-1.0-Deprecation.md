Box is [planning to deprecate TLS 1.0](https://developer.box.com/docs/tls-1). 

As that page makes clear, we can use a new end-point to test that the way you connect to the Box API will continue to work after you TLS 1.0 has been deprecated.

In order to make a request to that endpoint, you need to:

1. Create an authenticated instance of `Boxr::Client`.
2. Call the private `get` method on the client, using the endpoint in Box's documentation above.

For example, after logging in to your production system:

```ruby
folder_id = "123"

test_uri = "https://api-test.box.com/2.0/folders/#{folder_id}"

client = Boxr::Client.new(my_user_token)

client.send(:get, test_uri)
```

If your response is successful, then your system is ready for the deprecation of TLS 1.0.

If the response is not successful, **it is not a problem with Boxr**, as the gem does not determine which version of TSL/SSL to use.
