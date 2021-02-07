# Afficher un utilisateur

Retourne l'utilisateur correspondant au nom d'utilisateur passé en paramètre

**Url** : `/user/:username`

**Method** : `GET`

**Params** : `username=[String]` le nom de l'utilisateur

**body** : `none`

## Response

**Code** : `200 OK`

**Content example** :
```javascript 
 {
    "username": "myusername,
    "firstName": "My firstname",
    "lastName": "My lastname",
}
```

***

**Code** : `404 NOT FOUND`

**Content** : `{}`


