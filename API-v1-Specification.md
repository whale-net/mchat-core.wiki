# MChat API Specification
### Definitions and example usage of all mchat features in version 1.x

## Informational
| HTTP Method | Endpoint | Summary | link to spec |
| ----------- | -------- | ------- | ------------ |
| GET | /api/v1/ | Information about available endpoints. Not particularly useful. |

# Group
| HTTP Method | Endpoint | Summary | link to spec |
| ----------- | -------- | ------- | ------------ |
| GET | /api/v1/g/ | Logged in user's group listing |
| GET | /api/v1/g/?size=N | `N` groups returned |
| GET | /api/v1/g/?page=N | `N`th page of groups |
| CREATE | /api/v1/g/<id>/ | Create a group |
| DELETE | /api/v1/g/<id>/ | Delete a group |

# Message/Chat
| HTTP Method | Endpoint | Summary | link to spec |
| ----------- | -------- | ------- | ------------ |
| GET | /api/v1/c/<group_id>/ | retrieve messages from group |
| POST | /api/v1/c/<group_id>/ | send message to group |

## User management
| HTTP Method | Endpoint | Summary | link to spec |
| ----------- | -------- | ------- | ------------ |
| POST | /api/v1/u/login/ | log user in | [click](https://github.com/whale-net/mchat-core/wiki/-api-v1-u-login-)
| POST | /api/v1/u/logout/ | log user out |