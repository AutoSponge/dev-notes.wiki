* [decentralized video chat](https://github.com/ianramzy/decentralized-video-chat)
* [SSE example](https://gist.github.com/rauschma/5ac9c3b8ed708f244ad1f3ef6e6721cb)
* [browser 2020](https://github.com/luruke/browser-2020) list of "new" APIs
* [web sockets shared workers](https://ayushgp.github.io/scaling-websockets-using-sharedworkers/) cross-tab design
* [kv-storage](https://developers.google.com/web/updates/2019/03/kv-storage) built-in module replacing localStorage
* [web share api](https://codeburst.io/the-web-share-api-is-here-cb651d84eccd)
* [cache api](https://jsbin.com/yibivak/edit?html,output) browser [caches](https://developer.mozilla.org/en-US/docs/Web/API/CacheStorage) for use in window or worker
* [on-change](https://github.com/sindresorhus/on-change) example of Proxy and Reflect (with links to others)
* [structured cloning](https://dassur.ma/things/deep-copy/) deep copy JSON

# Accessibility
* https://www.w3.org/standards/webdesign/accessibility
* https://www.w3.org/TR/aria-in-html/#checklist (custom controls)
* https://w3c.github.io/Mobile-A11y-Extension/ (mobile)
* http://w3c.github.io/html-aria/ (html, aria)

# Universal Data
* [const.io](https://github.com/const-io) constants

# FileAPI
* [FileAPI](https://github.com/mailru/FileAPI) utilities

# WebRTC
- [jitsi](https://jitsi.org/built-on-jitsi/) video

# Forms
* [ppk on native validations](https://medium.com/samsung-internet-dev/native-form-validation-part-1-bf8e35099f1d)

# Speech Recognition
```js
x = new webkitSpeechRecognition()
x.continuous = true
x.interimResults = true
x.onresult = x => console.log(x.results[0][0].transcript)
x.start()

```

# HTML, CSS, JS, DOM
* [dialog polyfill](https://github.com/GoogleChrome/dialog-polyfill)
* [pup](https://github.com/ericchiang/pup) parsing HTML at the command line
* [whatwg specs](https://spec.whatwg.org/)
  * [html](https://html.spec.whatwg.org/)
  * [js](https://javascript.spec.whatwg.org/)
* [compatibility](http://www.quirksmode.org/dom/html/)
* [w3c html](http://w3c.github.io/html-reference/)
* [dom events](https://w3c.github.io/uievents/)
  * [key code](https://w3c.github.io/uievents-code/)
* [css prefetch](https://css-tricks.com/prefetching-preloading-prebrowsing/)
* [exploring es6](http://exploringjs.com/es6/)
* [HEAD](https://github.com/joshbuchea/HEAD) what goes in the head of a document
* [lebab](https://github.com/mohebifar/lebab) convert es5 to es6
* [common tags](https://github.com/declandewet/common-tags) html template literals
* [autofill](http://blog.cloudfour.com/autofill-what-web-devs-should-know-but-dont/)
* [resource cheat sheet](https://pbs.twimg.com/media/ClF6LgrUkAAx_Uz.jpg:large)

# Mobile
* [amp](https://www.ampproject.org/) (performance)
  * [html-to-amp](https://github.com/micnews/html-to-amp)
  * [amp-library](https://github.com/Lullabot/amp-library)

# Structured Data
* [examples](https://builtvisible.com/micro-data-schema-org-guide-generating-rich-snippets/)
* [schema.org](http://schema.org/docs/schemas.html)
  * [guide](https://developers.google.com/structured-data/?rd=)
  * [validator](https://developers.google.com/structured-data/testing-tool/)
  * [seo implications](http://blog.keithcirkel.co.uk/schema-org-the-new-generation-of-seo/)
  * [schema creator](http://schema-creator.org/)
  * [nu validator](https://validator.nu/)
  * [semantic extractor](https://www.w3.org/2003/12/semantic-extractor.html)
* [ldp](http://w3c.github.io/ldp-testsuite/)
* [rdf](https://www.w3.org/RDF/)
  * [validator](https://w3c.github.io/rdf-tests/)
* [json-ld](http://json-ld.org/)
* [hal](http://stateless.co/hal_specification.html) (hal, hal+json)
* [microformats](http://microformats.org/wiki/microformats2)
  * [guide](http://html5doctor.com/microformats/)
  * [microdata](http://html5doctor.com/microdata/)
  * [microdata and accessibility (readability mode)](https://scottvinkle.me/blogs/blog/how-html-microdata-helps-with-accessibility)
* [AMP](https://developers.google.com/structured-data/carousels/top-stories#markup_specification)

# Digital Publications (DPUB)
* [webmentions](https://nicolas-hoizey.com/2017/07/so-long-disqus-hello-webmentions.html)
* https://w3c.github.io/dpub-pwp/

# Protocols
* [mqtt](http://mqtt.org/) - machine-to-machine messaging
  * [mqtt.js](https://github.com/mqttjs/MQTT.js)
* [RabbitMQ](https://www.rabbitmq.com/)
  * [js](https://github.com/tjmehta/coworkers)