## A Component's lifecycle

A react component goes through the following stages:-

* Mounting
* Updating
* Unmounting

## What is children?

Children is whatever is in between the brackets when a react component is invoked.

## What is a single page application?

It is when we only use one html to render stuff on a website using javascript. We use routes to render components. We can use the BrowserRouter to render the main app and it renders the other routes for us. This is what it looks like.

``**`**import { BrowserRouter } from 'react-router-dom';**`**``

``**`**ReactDOM.render((**`**``
  ``**`**<BrowserRouter>**`**``
    ``**`**<App />**`**``
  ``**`**</BrowserRouter>**`**``
``**`**), document.getElementById('root'));**`**``