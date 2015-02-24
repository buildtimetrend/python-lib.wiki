# extract data from a Keen.io collection

`curl -X "GET" 'https://api.keen.io/3.0/projects/<project_id>/queries/extraction?event_collection=build_jobs&api_key=<read_key>&filters=%5B%7B%22property_name%22%3A%22buildtime_trend.project_name%22%2C%22operator%22%3A%22eq%22%2C%22property_value%22%3A%22ruleant%2Fgetback_gps%22%7D%5D'`

# delete data from a Keen.io collection

`curl -X "DELETE" 'https://api.keen.io/3.0/projects/<project_id>/events/build_jobs?api_key=<master_key>&filters=%5B%7B%22property_name%22%3A%22buildtime_trend.project_name%22%2C%22operator%22%3A%22eq%22%2C%22property_value%22%3A%22ruleant%2Fgetback_gps%22%7D%5D'`