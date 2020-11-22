- [javascript loading priorities](https://addyosmani.com/blog/script-priorities/)
- [blake3](https://github.com/connor4312/blake3) hasing in node and browser with webassembly
- [perfume](https://github.com/Zizzamia/perfume.js) user-centered front-end metrics app analytics
- [web vitals extension](https://github.com/GoogleChrome/web-vitals-extension)
- [simdjson](https://lemire.me/blog/2020/03/31/we-released-simdjson-0-3-the-fastest-json-parser-in-the-world-is-even-better/) fastest json parser
- [perflink](https://perf.link/) js benchmarks
- [V](https://vlang.io/) small, fast, C-speed language (similar to Go)
- [monitoring performance with the pagespeed insights api](https://dev.to/addyosmani/monitoring-performance-with-the-pagespeed-insights-api-33k7)
- [increase parallel workers in node](https://blog.plaid.com/how-we-parallelized-our-node-service-by-30x/)
- [preloadable workers](https://gist.github.com/developit/567dde2346d785b2628224fddbf6783c)
- [quicklink](https://github.com/GoogleChromeLabs/quicklink) prefetch in idle time
- [progressive tooling](https://progressivetooling.com/)
- [serviceworker recipies](https://serviceworke.rs/)
- [imaging-heap](https://github.com/filamentgroup/imaging-heap) cli tool to check responsive image markup
- [buffer-reuse-pool](https://github.com/mafintosh/buffer-reuse-pool)
- [speedscope](https://github.com/jlfwong/speedscope#usage) flamegraph for various formats
- [testmysite](https://www.thinkwithgoogle.com/feature/testmysite/) benchmarked mobile speed score from Google
- [wedgetail](https://github.com/ojkelly/wedgetail) time functions in node tests
- [nectar js](https://github.com/NectarJS/nectarjs) JS cross-platform compiler
- [img.decoding](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/decoding)
- [critical](https://github.com/addyosmani/critical) Extract & Inline Critical-path CSS in HTML pages
- [lightcrawler](https://github.com/github/lightcrawler) crawl site running lighthouse
- [perf.rocks](https://perf.rocks/) articles and tools
- [benny](https://github.com/caderek/benny) simple benchmarking framework
- [front-end perf roundup](https://paper.dropbox.com/doc/Draft-Front-End-Performance-Checklist-2020-Please-add-your-comments-TQq0j3asMeEV6a1TRZGpS) front-end performance article roundup from smashing mag
- [crypto-hash](https://github.com/sindresorhus/crypto-hash) async hashing in node
- [the tool](https://www.npmjs.com/package/thetool) CLI tool captures cpu, memory profiles for node
- [assemblyscript](https://github.com/AssemblyScript/assemblyscript) Typescript => WASM
- [native img lazyload](https://github.com/scott-little/lazyload)
- [uuid](https://gist.github.com/jed/982883)
- [puppeteer-performance](https://automationrhapsody.com/performance-testing-in-the-browser/)
  - [another](https://marmelab.com/blog/2018/07/18/accessibility-performance-testing-puppeteer.html)
  - [another](https://michaljanaszek.com/blog/test-website-performance-with-puppeteer#customPageMetrics)
- [rendering on the web](https://developers.google.com/web/updates/2019/02/rendering-on-the-web) - strategies for rendering and their pro/cons
- [afterFrame](https://github.com/andrewiggins/afterframe) run a function after browser renders raf
- [catapult](https://github.com/catapult-project/catapult)
- [worker-dom](https://github.com/ampproject/worker-dom) DOM api in a web-worker
- [razzle](https://github.com/jaredpalmer/razzle) SSR and hot module replacement (multi-framework)
- [perfume](https://github.com/Zizzamia/perfume.js) measure First (Contentful) Paint, Time to Interactive and First Input Delay
- [idlize](https://github.com/GoogleChromeLabs/idlize) idle until urgent pattern
- [idle-until-urgent](https://github.com/TehShrike/idle-until-urgent)
- [garie](https://github.com/boyney123/garie) OSS web performance monitoring
- [v8 tooling benchmark](https://github.com/v8/web-tooling-benchmark)
- [progressive tooling](https://github.com/GoogleChromeLabs/progressive-tooling) collection of tools
- [workerDOM](https://github.com/ampproject/worker-dom) move DOM manipulation to a web worker.
- [turbo-net](https://github.com/mafintosh/turbo-net) high speed TCP for node
- [leakage](https://github.com/andywer/leakage) memory leak tester for node
* [dbmonster benchmark](https://github.com/krausest/js-framework-benchmark) compares front-end frameworks
- [front-end perf checklist 2018](https://www.smashingmagazine.com/2018/01/front-end-performance-checklist-2018-pdf-pages/)
- [node-clinic](https://www.nearform.com/blog/introducing-node-clinic-a-performance-toolkit-for-node-js-developers/)

# Testing tools
- [k6](https://github.com/loadimpact/k6)

# Transpiler optimizations
- [faster.js](https://github.com/vzhou842/faster.js) babel optimizations

# Caching
* [cacheable-request](https://github.com/lukechilds/cacheable-request)
* [fast-memoize](https://github.com/caiogondim/fast-memoize.js)

# Preload, prefetch
* [priorities](https://medium.com/reloading/preload-prefetch-and-priorities-in-chrome-776165961bbf)
* [link uses](http://yoavweiss.github.io/link_htmlspecial_16)
* [lazy techniques](https://www.sitepoint.com/five-techniques-lazy-load-images-website-performance/)
* [yall](https://github.com/malchata/yall.js) yet another lazy loader
* [lozad](https://github.com/ApoorvSaxena/lozad.js) lazy images with IntersectionObserver
* [lazysizes](https://github.com/aFarkas/lazysizes) SEO-friendly lazy load images
* [progressive-image](https://github.com/craigbuckler/progressive-image.js) no deps, retina support
* [fetch-inject](https://github.com/jhabdas/fetch-inject)

# Perceived Performance
- [turbolinks](https://github.com/turbolinks/turbolinks)
  - see [history issue](https://gitlab.com/gitlab-org/gitlab-ce/issues/21722) which relates to RAM useage
- [jquery-pjax](https://github.com/defunkt/jquery-pjax)
- [nanoscheduler](https://github.com/choojs/nanoscheduler) schedule tasks for idle time

# CSS Inlining
* [usus](https://github.com/gajus/usus)

# V8 optimizations
* [fast properties](https://github.com/sindresorhus/to-fast-properties)
* [v8 parsing](https://docs.google.com/presentation/d/1b-ALt6W01nIxutFVFmXMOyd_6ou_6qqP6S0Prmb1iDs/edit#slide=id.p) presentation

# Images
* [image filters](https://css-tricks.com/contrast-swap-technique-improved-image-performance-css-filters/)
* [JPNG.svg](https://codepen.io/shshaw/pen/LVKEdv) compress JPGs with SVG
* [svgomg](https://github.com/jakearchibald/svgomg) optimize svgs
* [sharp](https://github.com/lovell/sharp) image processing
* [website speed test img analysis](https://www.smashingmagazine.com/2017/07/website-speed-test-image-analysis-tool/)
* [squip](https://github.com/technopagan/sqip) svg img placeholder
* [lazyload](https://github.com/verlok/lazyload)


# Streaming JSON
* [oboe.js](https://github.com/jimhigson/oboe.js/) (built using [clarinet](https://github.com/dscape/clarinet))
* [nano-json-stream-parser](https://github.com/MaiaVictor/nano-json-stream-parser)
* [jsonparser](https://github.com/creationix/jsonparse)

# Examples
- [native alternatives](https://github.com/lukeed/arr)
- [frameworks-bench](https://github.com/hbakhtiyor/node-frameworks-benchmark) benchmark frameworks with wrk
- [socket perf benchmarks](http://drewww.github.io/socket.io-benchmarking/)
- [1m socket connections](http://blog.caustik.com/2012/08/19/node-js-w1m-concurrent-connections/)
- [unordered array remove](https://github.com/mafintosh/unordered-array-remove)
- [newline json streaming](https://jakearchibald.com/2016/fun-hacks-faster-content/)
- [PRPL](https://developers.google.com/web/fundamentals/performance/prpl-pattern/) pattern for pwas

# Multi-threading
* [crypto-async](https://github.com/ronomon/crypto-async)
* [napajs](https://github.com/Microsoft/napajs) Microsoft multithreaded js runtime
* [node worker nodes](https://github.com/allegro/node-worker-nodes)
* [comlink-loader](https://github.com/GoogleChromeLabs/comlink-loader) load modules to a worker

# benchmarker
- [esbench](https://esbench.com/)

# Guides
* [the cost of js](https://medium.com/dev-channel/the-cost-of-javascript-84009f51e99e)
* [optimize for google pagespeed](https://moz.com/blog/how-to-achieve-100100-with-the-google-page-speed-test-tool)
* [FE checklist](https://www.smashingmagazine.com/2016/12/front-end-performance-checklist-2017-pdf-pages/)
* [profile node.js](https://nodejs.org/en/docs/guides/simple-profiling/)
* [cluster express](http://stackabuse.com/setting-up-a-node-js-cluster/)
* [multithread (child process)](https://medium.freecodecamp.com/node-js-child-processes-everything-you-need-to-know-e69498fe970a)

# Servers
* [fastify](https://github.com/fastify/fastify)

# Garbage Collection
* [node-weak](https://github.com/TooTallNate/node-weak)

# Script/css injection
* [fetch-inject](https://github.com/jhabdas/fetch-inject)

## Service Worker
* [service mocker](https://github.com/service-mocker/service-mocker) mock services inside service worker
* [swivel](https://github.com/bevacqua/swivel) pass messages between page and service worker
* [dynamic service worker](https://github.com/NascHQ/dsw) pwa helper
* [twilio offline](https://www.twilio.com/blog/2017/02/send-messages-when-youre-back-online-with-service-workers-and-background-sync.html)
* [pinterest/service worker toolbox](https://github.com/pinterest/service-workers)
* [guide to sw](https://glitch.com/edit/#!/offline-with-serviceworker?path=README.md:1:0)

# Benchmarks/Comparisons
* [stefan krause front-end frameworks](http://www.stefankrause.net/wp/?p=392)
* [repaint challenge](http://mathieuancelin.github.io/js-repaint-perfs/)
* [virtual-dom benchmarks](https://vdom-benchmark.github.io/vdom-benchmark/)
* [ui bench](https://localvoid.github.io/uibench/)

# Tools
- [blocked-at](https://github.com/naugtur/blocked-at) trace long-running synch operations
- [pprof](https://github.com/google/pprof) visualizing perf data
- [wrk](https://github.com/wg/wrk) http testing tool
- [hyperid](https://github.com/mcollina/hyperid)
- [speedracer](https://github.com/ngryman/speedracer)
* [server-timing](https://github.com/yosuke-furukawa/server-timing) middleware
* [seige](https://github.com/JoeDog/siege) request benchmarking
* [autocannon](https://github.com/mcollina/autocannon) request benchmarking
* [zipkin](http://zipkin.io/) distributed tracing system
* [fast-memoize](https://github.com/caiogondim/fast-memoize.js)
* [optimize-js](https://github.com/nolanlawson/optimize-js)
* [nodejs dashboard](https://github.com/FormidableLabs/nodejs-dashboard) telemetry graphs in terminal
* [artillery.io](https://github.com/shoreditch-ops/artillery)
* [step](http://step.exense.ch/)
* [nightmare-har](https://www.npmjs.com/package/nightmare-har-plugin) collect har files using nightmare/electron
* [pwmetrics](https://github.com/paulirish/pwmetrics)
* [marky](https://github.com/nolanlawson/marky) high resolution timer with labels
* [progressive jpegs](http://yuiblog.com/blog/2008/12/05/imageopt-4/) and [this](http://calendar.perfplanet.com/2016/even-faster-images-using-http2-and-progressive-jpegs/)
* [nanobench](https://github.com/mafintosh/nanobench) TAP-like output
* [appmetrics](https://github.com/ebidel/appmetrics.js) collect timing info and send to google analytics
* [os-utils](https://github.com/oscmejia/os-utils) perf metrics for node.js

# Native interface
* [fastcall](https://github.com/cmake-js/fastcall) call C fns

# Memory
* [flat-js](https://github.com/lars-t-hansen/flatjs) flat memory lib for js