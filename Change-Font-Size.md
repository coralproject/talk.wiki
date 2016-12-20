For this feature, you'll need familiarity with **React** and **Redux**.

## Build a button on the front end to change font size

1. Create a new directory under `client` called `coral-plugin-fontsize.` 
2. Build a React component for updating font size (here’s an example of a component for a [Like Button](https://github.com/coralproject/talk/blob/master/client/coral-plugin-likes/LikeButton.js).)
    1. You can import buttons and other elements from [coral-ui](https://github.com/coralproject/talk/tree/master/client/coral-ui/components).
    2. [Material Icons](https://material.io/icons/) are [supported](https://github.com/coralproject/talk/blob/master/client/coral-plugin-likes/LikeButton.js#L44-L45).
    3. You can add necessary styles to `[client/coral-embed-stream/style/default.css](https://github.com/coralproject/talk/blob/master/client/coral-embed-stream/style/default.css)`, where they will be easy for newsrooms to modify.
3. Add your new element to `client/coral-embed-stream/src/CommentStream.js` [like so](https://github.com/coralproject/talk/blob/master/client/coral-embed-stream/src/CommentStream.js#L167-L177).
4. Modify the font size of the document body.
    1. Your setting information will be available in `client/coral-embed-stream/src/CommentStream.js` as `this.props.userData.settings` [like so](https://github.com/coralproject/talk/blob/master/client/coral-embed-stream/src/CommentStream.js#L101).
