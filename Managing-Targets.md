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

#{
#  "active_flag": true,
#  "current_month_recos": 0,
#  "database_name": "Arpia",
#  "previous_month_recos": 0,
#  "result_code": "Success",
#  "status": "success",
#  "target_name": "UID:51-PID:188-",
#  "total_recos": 0,
#  "tracking_rating": 0,
#  "transaction_id": "4058769350754baaa2fdfa11afe2040d",
#  "upload_date": "2019-11-18"
#}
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

## All

## Upload

## Update