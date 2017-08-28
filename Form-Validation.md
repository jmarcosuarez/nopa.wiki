# Form validation
In this app I have explored an alternative way to approach form validation, the usual would be having a HOC wrap the form, injecting state and running validation against that state. But I meant to go a step further and separate validations from the state itself.
### A solution for validating the input independent from the form itself
To avoid running validations through state, I use the library called “spected”. _See https://github.com/25th-floor/spected_
Spected takes care of running predicate functions against the provided form inputs, thus separating the validation from the input. Basically the user just needs to define a number of validation rules for the inputs. Then pass this validation object, along with the input data, to the function validate presented on the library. That function validate will return the errors present in the form, if any. This way it is possible to extract the validation from the form very easily.

### Connecting the validation with the form
The Higher Order Component needs access to the validation rules. I could hardwire the validation rules with the HOC but a more sensible approach is to enable the user to define and name specific predicates as needed, overriding existing defaults when calling the form component (as if it was a library).
In a sense, we are passing specific validations via a config object to our HOC. I have made a difference in between validating after submitting the form, as opposed to dynamic onChange or onBlur validations:
1. Validating after submitting the form means to send an array of items as an input and validate that all are valid. Prior to sending the form.
2. Dynamic onChange or onBlur validations: In the case of onChange validations means passing the input name/value to the spected library. Any error will show instantly and while the user is still typing in the form field.
The HOC also needs to be passed in a submit function callback. This action in connected to redux and so it exist in the action folder (the user action creator file). OnLogInUser  is the function that is called when sending the login form and pretends to make an auth call to the server with a fixed success callback returned, afterwards it will: 
    1. Save the form data to the redux store
    2. Redirect the user to the “/statement ” route – as if logging was successful
    3. Fetch the data we need for the statement's list.

Also, the user needs to pass a values object into the form that contains the form state. In this case I left the form state as local in the LoginPage.js file in the containers folder, but it could have been placed as well in the redux store.