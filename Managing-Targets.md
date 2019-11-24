# This section provides methods to manage targets from Vuforia.

First of all, configure the environment keys to get access to Vuforia. It can be done via:

```ruby
Vufer.configure do |config|
  config.access_key = 'MY_ACCESS_KEY'
  config.secret_key = 'MY_SECRET_KEY'
end
```

## Summary

This methods returns a summary of a specific image in a database.

```ruby
Vufer::Target.summary('2097ce564b7248038b2565671f3f9a1a')
```

```json
{
  "active_flag": true,
  "current_month_recos": 0,
  "database_name": "Database Name",
  "previous_month_recos": 0,
  "result_code": "Success",
  "status": "success",
  "target_name": "UID:51-PID:188-",
  "total_recos": 0,
  "tracking_rating": 0,
  "transaction_id": "4058769350754baaa2fdfa11afe2040d",
  "upload_date": "2019-11-18"
}
```

## Create

You can add targets to a Cloud Database using the Vuforia Web Services REST API using Vufer.

You can view the docs about the params.

```ruby
Vufer::Target.create('My target name', 'https://arpia.pro/path/to/image.png', 50, true, nil)
```

And the return is the Target ID from Vuforia.

```json
{
  "result_code": "TargetCreated",
  "transaction_id": "187f64d4539e4731a1844abb371e73ff",
  "target_id":"2097ce564b7248038b2565671f3f9a1a"
}
```

## Find

Find a specific target on Vuforia Web Services API.

```ruby
Vufer::Target.find('2097ce564b7248038b2565671f3f9a1a')
```

```json
{
  "result_code": "Success",
  "status": "success",
  "target_record": {
    "active_flag": true,
    "name": "LogoComFundoClaro",
    "reco_rating": "",
    "target_id": "8c6f38cd1a084adf92aad3541c83db37",
    "tracking_rating": 0,
    "width": 50
  },
  "transaction_id": "40891d0e69d54a21b0f43c964cbab36f"
}
```

## All

List all targets associated with server access keys and cloud database.

```ruby
Vufer::Target.all
```

```json
{
  "result_code": "Success",
  "results": [
    "8c6f38cd1a084adf92aad3541c83db27",
    "bab51c2322ee40819aa932491474e97b"
  ],
  "transaction_id": "426f60669af74660a0fbcf2d39d50119"
}
```

## Create

Creates a new target on Vuforia Web Services API. It accepts the following params:

- Name [String] The name of the image to create
- FileURL [String] Contains the base64 encoded binary recognition image data
- Width [Fixnum] Width of the target in scene unit
- ActiveFlag [Boolean] Indicates whether or not the target is active for query, default: false
- Metadata [Hash] The base64 encoded application metadata associated with the target

```ruby
Vufer::Target.create('Target Name Test', 'path/to/image.jpg')
```

```json
{
  "result_code": "TargetCreated",
  "target_id": "2097ce564b7248038b2565671f3f9a1a",
  "transaction_id": "187f64d4539e4731a1844abb371e73ff"
}
```

## Update