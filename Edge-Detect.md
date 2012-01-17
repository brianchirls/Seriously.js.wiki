## [seriously.edge.js](https://github.com/brianchirls/Seriously.js/blob/master/effects/seriously.edge.js)

[Edge detection](http://en.wikipedia.org/wiki/Edge_detection) results in an image that is mostly black except for bright areas that correspond to edges in the original image. It is usually used for feature detection and extraction, but it can be combined with other effects and looks pretty neat on its own.

## Parameters
- `source` (image) - image to be processed
- `mode` (enum) - which algorithm to use for edge detection
  - options:
    - 'sobel': use [Sobel operator](http://en.wikipedia.org/wiki/Sobel_operator)
    - 'frei-chen': less sensitive to noise than Sobel
  - default: sobel

## Notes
See [this article](http://rastergrid.com/blog/2011/01/frei-chen-edge-detector/) for an explanation of the difference between the two modes.

## Roadmap
- Allow edge detection on a per-channel basis

## Credits and License
By Brian Chirls

Released under MIT License along with Seriously.js

Inspired by an [article by Daniel Rákos (a.k.a. aqnuep)](http://rastergrid.com/blog/2011/01/frei-chen-edge-detector/).