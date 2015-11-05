## Spec for **AppbaseReact**

this.**bindDocument(**``Stream.Readable`` function() {}, react_var**)**  

> The first argument is a function that returns a ``Stream.Readable`` object. The resulting stream object is bound to this.state[react_var].

this.**bindSearchStream(**``Stream.Readable`` function() {}, react_arr**)**  

> The first argument is a function that returns a ``Stream.Readable`` object which contains an array. The resulting stream object array is bound to this.state[react_arr].

## Syncing with Appbase App

Mixin should call ``appbaseRef.index()`` method when ``this.state[react_var]`` is updated for a document or when a search result stored in ``this.state[react_arr][i]`` i<sup>th</sup> index is updated.