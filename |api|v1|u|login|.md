### POST - /api/v1/u/login/
Logs user in. Currently user must login using a JSON payload. See [issue #16](https://github.com/whale-net/mchat-core/issues/16) about correcting it. Sends

```
// saves session cookie in file cookies.txt
$ curl -b cookies.txt \
    --header 'Content-Type: application/json' \
    --request POST \
    --cookie-jar cookies.txt \
    --data '{"username":"alex", "password":"password"}' \
    localhost:8000/api/v1/u/login/

```
RETURNS
```
// valid login (may want to consider just using the 200 ok)
HTTP/1.0 200 OK 
{
  "logged_in": true,
  "username": "alex"
}
```
```
//invalid login
{
  "message": "Unauthorized",
  "status_code": 401
}
```

