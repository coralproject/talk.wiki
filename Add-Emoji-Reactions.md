For this feature, you'll need familiarity with **React**.

1. Create a new directory under `client` called `coral-plugin-reactions.` 
2. Build a React component for selecting a reaction emoji (here’s an example of a component for a [Like Button](https://github.com/coralproject/talk/blob/master/client/coral-plugin-likes/LikeButton.js).)
  1. You can import buttons and other elements from [coral-ui](https://github.com/coralproject/talk/tree/master/client/coral-ui/components).
  2. [Material Icons](https://material.io/icons/) are [supported](https://github.com/coralproject/talk/blob/master/client/coral-plugin-likes/LikeButton.js#L44-L45).
  3. You can add necessary styles to `[client/coral-embed-stream/style/default.css](https://github.com/coralproject/talk/blob/master/client/coral-embed-stream/style/default.css)`, where they will be easy for newsrooms to modify.
  4. You can post an reaction to a comment with `[postAction](https://github.com/coralproject/talk/blob/master/client/coral-framework/actions/items.js#L205-L218)`, [here's an example of how to do so](https://github.com/coralproject/talk/blob/master/client/coral-plugin-likes/LikeButton.js#L19-L27).
3. Add your new element to `client/coral-embed-stream/src/CommentStream.js` [like so](https://github.com/coralproject/talk/blob/master/client/coral-embed-stream/src/CommentStream.js#L167-L177).
  1. Make sure to pass in the `postAction` function from `this.props.postAction.`
  2. Actions on a given comment will be available [like so](https://github.com/coralproject/talk/blob/master/client/coral-embed-stream/src/CommentStream.js#L170), and will follow the [Actions schema](https://github.com/coralproject/talk/blob/master/docs/swagger.yaml#L456-L468).
