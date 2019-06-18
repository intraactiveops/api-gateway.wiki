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
A child is a child table with _Has One_ relation, and children is a child table with _Has Many_ relation. To create an entry with child or children table data, just structure the parameter as shown in the given example. _user_basic_information_ and _user_educational_backgrounds_ has equivalent table in the database. A child table uses singular name(_user_basic_information_), and children uses plural name(_user_educational_backgrounds_). Child table has a value of an object and Children table has a value of array of objects
```javascript
let param = {
  email: 'john@yahoo.com',
  password: 'johnthedoer',
  user_basic_information: {
    first_name: 'John',
    last_name: 'Doe'
  },
  user_educational_backgrounds: [{
    year_started: '2014',
    year_ended: '2019',
    school: 'University of San Carlos'
  }, {
    year_started: '2011',
    year_ended: '2013',
    school: 'University of the People'
  }]
}

this.apiRequest('user/create', param, (response) => {
  console.log(response[data']) 
  /* the output is: 
    {
      id: 1, 
      user_basic_information: {id: 1}, 
      user_educational_backgrounds:[{id: 1}, {id: 2}]
    }

  */
}, (erroResponse) => {
  // Error Handling here
})
```
## Retrieve
Retrieve API follows the concept of _what-you-want-is-what-you-get_. 