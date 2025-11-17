# url-shortner-serverless
- this serverless architecture will shorten url provided in the body, stores the shorthand in dynamodb table and returns full url when shorthand code is passed as inout

- create dynamodb table to store key value pairs of shorthand and full url
  <img width="1878" height="723" alt="image" src="https://github.com/user-attachments/assets/00ba2075-6582-46dd-9109-5fdd3248ea06" />
give short_code as partition key so that each entry is uniquely identified based on that

- ccreate lambda function to handle the business logic to shortne the url
  ```
  import json
  import boto3
  import string
  import random
  
  dynamodb = boto3.resource('dynamodb')
  table = dynamodb.Table('urlshortner')

  def generate_short_code():
    chars = string.ascii_letters + string.digits
    return ''.join(random.choice(chars) for _ in range(6))

  def lambda_handler(event, context):
    http_method = event['httpMethod']

    if http_method == 'POST':
        # Create a short URL
        body = json.loads(event['body'])
        long_url = body['long_url']
        short_code = generate_short_code()

        table.put_item(Item={
            'short_code': short_code,
            'long_url': long_url
        })

        return {
            'statusCode': 200,
            'body': json.dumps({'short_code': short_code})
        }

    elif http_method == 'GET':
        # Redirect to the long URL
        short_code = event['queryStringParameters']['short_code']
        response = table.get_item(Key={'short_code': short_code})

        if 'Item' not in response:
            return {
                'statusCode': 404,
                'body': json.dumps({'error': 'Short URL not found'})
            }

        long_url = response['Item']['long_url']
        return {
            'statusCode': 301,
            'headers': {'Location': long_url}
        }

    else:
        return {
            'statusCode': 400,
            'body': json.dumps({'error': 'Invalid HTTP method'})
        }
        ```

  <img width="1864" height="735" alt="image" src="https://github.com/user-attachments/assets/b677ae0b-35f6-4bd5-913d-b7eb785e5466" />

- now create HTTP api to handle the incoming traffic and invoke lambda function
  /post --> invoke lamnda --> store shorthand in dynamodb
  /redirect --> invoke lambda --> fetch original url --> return in response body
  <img width="1914" height="601" alt="image" src="https://github.com/user-attachments/assets/f8800a1b-eba9-4075-a09e-52f4aea06fe5" />

- now lets test from lambda console
  <img width="1910" height="741" alt="image" src="https://github.com/user-attachments/assets/79c5306c-a8cf-422b-a044-7677bd60991d" />
<img width="1901" height="669" alt="image" src="https://github.com/user-attachments/assets/8f0ffe94-1f54-457e-8cf1-9d6a2b46ecd3" />

<img width="1910" height="782" alt="image" src="https://github.com/user-attachments/assets/7bfc5efa-6e03-44c2-a9f8-098369d1349d" />
working fine -- shortcode is "tvlY0q"
<img width="1906" height="520" alt="image" src="https://github.com/user-attachments/assets/cd12cd1d-606d-4c95-b01c-6b10429ecf05" />

<img width="1906" height="792" alt="image" src="https://github.com/user-attachments/assets/a55ef2db-2bf3-4177-8a85-a689bebf8470" />
redirect to original when /redirect is tested

<img width="1900" height="748" alt="image" src="https://github.com/user-attachments/assets/75bfab44-f9b9-46e8-85f9-d334816be674" />


        
