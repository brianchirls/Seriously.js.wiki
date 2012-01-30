## Detect compatibility and fail gracefully<a name="incompatible"/>

Unfortunately, WebGL is not yet available everywhere, so some users aren't going to be able to view content created with Seriously.js. (See the "Requirements" section of the [Seriously.js README](https://github.com/brianchirls/Seriously.js/blob/master/README.md) for more information.) To provide the best experience for all your users, it's a good idea to make sure your site fails gracefully when the technical requirements are not met. Rather than allowing your script to break, hide any broken content and display a helpful support message offering guidance on how to address the problem. Many demos and tutorials will skip this step for the sake of brevity, but it's important for any complete, publicly available site.

In most cases, there are a few reasons why Seriously.js might not work:

1. Your site is being viewed in an old browser that doesn't support the `<canvas>` element. This applies only to very old browsers, such as Internet Explorer before version 9.

2. The browser doesn't support WebGL. This applies to Internet Explorer, Safari, Opera and most mobile browsers.

3. The browser supports WebGL, but it is run on a system with old graphics hardware or old video drivers that don't sufficiently support the underlying OpenGL technology.

Seriously.js provides the `incompatible` method to help you determine whether the environment supports it and, if not, which support message to use. It can be used statically, as in the following simple example:

  if (Seriously.incompatible()) {
    console.log('Seriously is not supported');
    //hide content, display alternate content or error message
  }

If Seriously is supported, `.incompatible()` returns false. Otherwise, it returns a string that indicates the probable cause of failure.

    var msg = '', status = Seriously.incompatible();
    if (status) {
      if (status === 'canvas') {
        msg = 'Your browser does not support HTML Canvas. Please consider upgrading.';
      } else if (status === 'webgl') {
        msg = 'Your browser does not support WebGL. Please try Firefox or Chrome.';
      } if (status === 'context') {
        msg = 'Your graphics hardware does not support WebGL. You may need to upgrade your drivers.';
      } else {
        msg = 'Unable to display content.'; //unknown error
      }
      //display error message, hide main content and display alternate content
    } else {
      //create Seriously instance, set up nodes and .go()
    }

In certain cases, you may make use of plugin effects that requires advanced hardware features beyond basic WebGL (e.g. [WebGL extensions](http://www.khronos.org/registry/webgl/extensions/) or [vertex textures](http://stackoverflow.com/questions/4349389/webgl-texture-access-in-a-vertex-shader)). Seriously makes it easy to detect those features by passing the name of the plugin to `incompatible` as in this example:

    if (Seriously.incompatible('fancy-effect')) {
      /* we can't use this effect, so remove it, replace it with something else,
         or use fallback content */
    }

Finally, if we want to be very thorough, we can use `incompatible` as an instance method to verify that your entire composition will run. Used in this way, Seriously will verify first that the browser supports WebGL and then that it supports any effects included in your composition. An incompatible plugin will result in a string starting with 'plugin-' and then the name of the first plugin that failed.

    var comp, effect;
    comp = new Seriously();
    console.log(comp.incompatible()); // false. everything is fine.
    
    effect = comp.effect('fancy-effect');
    console.log(comp.incompatible()); // returns 'plugin-fancy-effect' if unsupported

