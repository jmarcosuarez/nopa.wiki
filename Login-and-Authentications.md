There are different ways to implement authentication on react apps. React router has support for route navigation hooks that check if a user is logged in (the _onEnter_ route navigation callback), but an alternate method uses React components to structure an app into “logged in” and “logged out” sections.

### What we want to accomplish
When the user lands on a route that requires to be logged in, we first want to check if they are logged in. If they are, they can proceed to the route like normal.
If they are not logged in, the user must first go to a login/register page. At the conclusion of the login/registration flow, we should redirect them to the route they initially requested.

### The approach
Creating a React Component (HOC) that contains login logic. This component wraps all of the routes that require an authenticated user.
_EnsureLoggedIn_ is a Route component without a path prop but it behaves like any other React component. Because _EnsureLoggedIn_ wraps our checkout and account routes, any logic we store inside _EnsureLoggedIn_ will run before its children.
When working with Redux, it is easy to make the container a connected component and have access to the global state tree to determine if a user is logged in or not.

### The _EnsureLoggedIn_ Higher Order Component
The job of the _EnsureLoggedIn_ is to listen for navigation to a nested route and ensure that the user is logged in. If the user is logged in, the component does nothing and simply renders its children (the requested route). If the user is not logged in, _EnsureLoggedIn_ should record the current URL for the purposes of later redirection, and then direct users to the login page.
Note: for the purposes of simplicity we assume that a user’s login state is accessible on the global state tree at “_user.loggedIn_”. 



