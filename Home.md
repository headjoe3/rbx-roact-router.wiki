# Roact Router Basics
Roact Router is a module that provides routing components for Roact based off of React Training's [React Router](https://reacttraining.com/react-router/)

## Router
(Full API: https://github.com/headjoe3/rbx-roact-router/wiki/Router)

The Router component is a path-based browsing space that holds a set of routes, which are conditionally visible based on matching paths.


```jsx
<Router>
    <Route exact={true} path='/' component={HomePage}/>
    <Route path='/about' component={AboutPage}/>
    <Route path='/contact' component={ContactPage}/>
</Router>
```
The router can route to a single URL at a time, and the Route components update their visibility based on the Router URL.

The default router path is `'/'`

#### Caching
A router can optionally cache inactive routes. If `caching` is enabled, inactive routes _will not be reconciled_, and will simply appear in a frame with `Visible` set to `false`. This means that rendered components will not re-mount every time the router redirects to a new route, and Instances will not be created or destroyed excessively.
```jsx
<Router caching={true}>
    <Route Key="Menu1" exact={true} path='/' component={Menu1}/>
    <Route Key="Menu2" path='/menu2' component={Menu2}/>
</Router>
```
Nested routes without caching (Menu 1 is active; Menu 2 is inactive):

![Caching disabled](https://i.imgur.com/XlHiiOi.png)

Nested routes with caching (Menu 2 is still inactive, but it is placed in an invisible frame):

![Caching enabled](https://i.imgur.com/Pxj8ssQ.png)

## Switch
(Full API: https://github.com/headjoe3/rbx-roact-router/wiki/Switch)

A switch prevents multiple routes from being active at the same time. You can use switches to resolve missing paths
```jsx
<Router>
    <Switch>
        <Route path="/home" component={HomePage}/>
        <Route path="/about" component={AboutPage}/>
        <Route path="/contact" component={ContactPage}/>
        <Route path="/" render={() => (
            <Redirect to="/home"/>
        )}/>
    </Switch>
</Router>
```
The last route acts as a default path, since all Router URLs will match `'/'`

## Route
(Full API: https://github.com/headjoe3/rbx-roact-router/wiki/Route)

A route renders a single static component when the router's URL resolves to the route's path.

```jsx
<Route path='/path/to/route' component={MyComponent}/>
```
Unless the `exact` propertyis assigned, all sub paths will be caught by the route. For example:

```jsx
<Route path='/' component={MyComponent}/>
```
will catch all routes that begin with '/'. If you only want the literal path "/" to resolve to a route, use the `exact` property
```jsx
<Router>
    <Switch>
        <Route exact={true} path="/" component={HomePage}/>
        <Route path="/about" component={AboutPage}/>
        <Route path="/" render={() => (
            <Redirect to="/"/>
        )}/>
    </Switch>
</Router>
```