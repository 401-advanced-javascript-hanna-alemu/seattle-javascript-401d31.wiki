# What is Thunk? 

It’s basically just a special name for a function that’s returned by another! It looks like this...

``function wrapper_function() {
  // this one is a "thunk" because it defers work for later:
  return function thunk() {   // it can be named, or anonymous
    console.log('do stuff now');
  };
}``

* In redux, it is helpful in simplifying the process of writing types and actions because they are error prone.It will look something like this...

`function logOut() {
  return function(dispatch, getState) {
    return axios.post('/logout').then(function() {
      // pretend we declared an action creator
      // called 'userLoggedOut', and now we can dispatch it
      dispatch(userLoggedOut());
    });
  };
}`