# Modifier un utilisateur

Modifier l'utilisateur correspondant au nom passé en paramètre

**Url** : `/user/:username`

**Method** : `PUT`

**Params** : `username=[String]` le nom de l'utilisateur

**Body example** :
```javascript 
 {
    "username": "myusername,
    "firstName": "My firstname",
    "lastName": "My lastname",
}
```

## Response

**Code** : `200 OK`

**Content** : `{}`

***

**Code** : `404 NOT FOUND`

**Content** : `{}`