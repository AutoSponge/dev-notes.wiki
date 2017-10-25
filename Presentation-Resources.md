# A Developer's Guide to Web Accessibility in the Enterprise

"A developer" (aka 'me')

## Outline
1. History of policy, law, regulation, legal actions, technology:accessibility
1. Tolerated vs. apprecaited
1. priviledge
  - Steady employment for year(s)
  - Do not fear getting fired or laid off
  - Do not rely on employer for benefits or care that would not be available if unemployed
  - I can work onsite (provide my own transportation)
  - I'm a citizen (no IH1 costs/issues)
  - I didn't go through a "scholarship" program
  - I'm a senior developer
  - Invisible disability
  - White
  - Cisgender
  - Hetero(ish)
  - https://www.buzzfeed.com/regajha/how-privileged-are-you?utm_term=.ra88Reb11#.feKvJBExx
  - (language) accent
1. Expectations don't always cross boundaries (org, state, country) think students, employees, business partners, satellite offices, acquisitions
1. [Testing with PWD](https://axesslab.com/seven-tips-for-user-testing-with-users-with-disabilities/)

## Things to Research
- institutional change (reasons for change, mechanisms, etc.)

## Notes
- joke: Not _The_ Enterprise :rocket:
- meme: Your policies are bad and you should feel bad
- [7-steps to it a11y compliance](https://er.educause.edu/articles/2017/9/seven-steps-toward-it-accessibility-compliance)
- [building a11y](https://medium.com/@mgifford/building-in-digital-accessibility-d265235ce8e2)
- [maturity model](https://developer.paciellogroup.com/blog/2014/06/accessibility-maturity-continuum/)
- [ebay preso] MISSING
  - [oatmeal](https://www.gitbook.com/book/ebay/oatmeal/details)
- [eu directive](https://axesslab.com/web-accessibility-directive/)
- [what to expect when you're expecting accessibility](https://accessibility.blog.gov.uk/2016/12/02/how-to-make-accessibility-easier-for-service-teams/)
- [7 steps to compliance](https://er.educause.edu/articles/2017/9/seven-steps-toward-it-accessibility-compliance)

# a11y design
- [volume](https://uxdesign.cc/the-worst-volume-control-ui-in-the-world-60713dc86950)
- [volume](https://www.designernews.co/stories/84443-redditors-design-worst-volume-sliders-possible)
- [phone](https://qz.com/679782/programmers-imagine-the-most-ridiculous-ways-to-input-a-phone-number/)


# a11yform
- focus-within: https://css-tricks.com/almanac/selectors/f/focus-within/
- make clear that :invalid works for no-js & constraint validation (custom message), aria-invalid for everything else (js only)
- use js to remove required so that the instant validation suck doesn't happen, add it back on submit (leave aria-required the whole time?)
- https://twitter.com/neiltyson/status/906893575916445696
- use italics for placeholder and ensure contrast p.269 heydon
- add reveal pw p.277
- explain how native jumps to first invalid but only desirable for [enter] submit. Non-enter submit should display message above submit with affordance to first invalid p.282
- debounce or swap live fields to prevent SR "stutter" on rapid changes p.286 or https://github.com/Heydon/on-demand-live-region or https://github.com/AlmeroSteyn/react-aria-live

## In Defense of Native Form Validations
- [ppk pt1](https://medium.com/samsung-internet-dev/native-form-validation-part-1-bf8e35099f1d)
- [ppk pt2](https://medium.com/samsung-internet-dev/native-form-validation-part-2-552c78f563b)
- [ppk files](https://quirksmode.org/forms/)
- [validity polyfill](https://css-tricks.com/form-validation-part-3-validity-state-api-polyfill/) basically, code you need to replicate it
- [html5 rocks article](https://www.html5rocks.com/en/tutorials/forms/constraintvalidation/)
  - [bubble](http://developer.telerik.com/featured/building-html5-form-validation-bubble-replacements/)
- [a11y error messages](https://hiddedevries.nl/en/blog/2017-04-04-how-to-make-inline-error-messages-accessible?s=2017-04-04-how-to-make-error-messages-accessible) (follows ppk's article)
- [dq art](https://www.deque.com/blog/accessible-client-side-form-validation-html5-wai-aria/)
- [inline errors](https://hiddedevries.nl/en/blog/2017-04-04-how-to-make-inline-error-messages-accessible?s=2017-04-04-how-to-make-error-messages-accessible)

## React
- [react approaches](http://moduscreate.com/reactjs-form-validation-approaches/)
- [react patterns](https://medium.com/@gaperton/managing-state-and-forms-with-react-part-1-12eacb647112)
- [react-redux-form](https://davidkpiano.github.io/react-redux-form/docs/guides/compare-redux-form.html)
- [redux-form](https://github.com/erikras/redux-form)

## Other
- [polyfill?](http://tests-anciens.ljouhet.net/webshims/demos/webforms/1-webforms-lang-custom-bubble.html)
  - [polyfill](https://css-tricks.com/form-validation-part-3-validity-state-api-polyfill/)
- [paul j adams - forms](https://www.deque.com/blog/accessible-client-side-form-validation-html5/)
- [paul j adams - preso](http://pauljadam.com/forma11y/)

## Issues: 
- AT does not read the custom validationMessage
- AT does not read the default validationMessage
- aria-invalid=true does not set checkValidity to false
- aria-invalid=true does not trigger :invalid css selector

## Pros:
- Jumps to the invalid field on submit
- [i18n](https://w3c.github.io/html/sec-forms.html#implementation-notes) when browsers support it, you're good
- first rule of aria is don't use aria if you don't have to

## Warn:
- don't break autofill/autocomplete
- aria-hidden doesn't work on labels

## Ref:
- [attr MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/attr)
- [caniuse constraint-validation api](http://caniuse.com/#feat=constraint-validation)
- [ppk's form table](https://quirksmode.org/dom/forms/index.html)
- [form usability](https://static.lukew.com/webforms_lukew.pdf)

concept: Rejection vs. validation

## Float-labels
- [brad frost](http://bradfrost.com/blog/post/float-label-pattern/)

http://w.brendandawes.com/blog/conferences
- https://confs.tech/
- https://github.com/conferenceradar/list