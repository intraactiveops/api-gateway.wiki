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

this.apiRequest('user/create', param, (response) => {
  console.log(response[data']) // the output is: {id: 1}
}, (erroResponse) => {
  // Error Handling here
})
```
### Create with child and/or children
A child is a child table with _Has One_ relation, and children is a child table with _Has Many_ relation. To create an entry with child or children table data, just structure the parameter as shown in the given example. _user_basic_information_ and _user_contact_numbers_ has equivalent table in the database. A child table uses singular name, and children uses plural name(_user\_contact_numbers_)
```javascript
let param = {
  email: 'john@yahoo.com',
  password: 'johnthedoer',
  user_basic_information: {
    first_name: 'John',
    last_name: 'Doe'
  },
  user_contact_numbers
}

this.apiRequest('user/create', param, (response) => {
  console.log(response[data']) // the output is: {id: 1}
}, (erroResponse) => {
  // Error Handling here
})
```