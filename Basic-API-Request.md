# Basic API Request
The API gateway supported the standard _CRUD_ operations.All operations are using POST method. The reason for using one method is to remove the hustle of double checking what method is being used.

Please note that all sample codes in frontend is using vue-web-core component.

## Create
`<api-resource>/create`
### Simple Create
To create a single entry, just send in param the data.
```javascript
let param = {
  email: 'john@yahoo.com',
  password: 'johnthedoer'
}
```