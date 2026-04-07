# nodeapp
hello world en node

PostTest:

```bash
curl --request PUT \
  --url http://localhost:3000/post-test \
  --header 'Accept: */*' \
  --header 'Accept-Encoding: gzip, deflate, br' \
  --header 'Connection: keep-alive' \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: EchoapiRuntime/1.1.0' \
  --data '{
    "movies": [
        "The Matrix",
        "Blade Runner",
        "2001: A Space Odyssey"
    ]
}'```