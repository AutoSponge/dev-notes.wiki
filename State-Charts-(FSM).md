- [guidelines](https://kyleshevlin.com/guidelines-for-state-machines-and-xstate)
- [model-based testing w/ cypress](https://timdeschryver.dev/blog/generated-tests-with-xstate-and-cypress)
- [model-based testing react](https://www.youtube.com/watch?v=pA3DXExjKqI)
- [undo/redo in react](https://dev.to/robertbroersma/undo-redo-in-react-using-xstate-23j8)

## Vue
- [xstate vue cypress](https://glebbahmutov.com/blog/cypress-and-xstate/)
- [vue + xstate preso](https://docs.google.com/presentation/d/1CBxZIpqIw-jZZaO-UuPjMzyWZjVSbdmsRL85C7c-wmA/edit#slide=id.g73565a0cdc_0_139)
- [staring with xstate](https://dev.to/jasmin/starting-with-state-machine-and-xstate-1972)
- [vue with xstate](https://frontstuff.io/using-state-machines-in-vuejs-with-xstate)
- [replacing veux with xstate](https://dev.to/felix/replacing-vuex-with-xstate-3097)

# Conventions
- event types:
    - SNAKE_CASE and all caps
    - "NAMESPACE.WITH_DOT" (must be quoted) // !verify need
    - verb words (e.g., SUMBIT, CLICK) or state-based event (e.g., FAIL => FAILURE)
- states:
    - in config
    - camelCase
    - state/status words: loggedIn, loggedOut, loading (i.e., "the X state")
- services:
    - in options object
    - main mode of carrying external stimuli (events) to the machine
- actions:
    - in options object
    - uses `assign` to update context from `event` data (`(ctx, evt) => assign({prop: evt.prop})`
    - "fire-and-forget" side effects
    - works like hooks "before, after, during"
- services:
    - in options object
    - used for communication between "actors"
    - invoking:
        - used for promises, callbacks, and other machines (onDone, onError)
- activities:
    - on-going actions


# Resources
- [robot](https://github.com/matthewp/robot) A functional, immutable Finite State Machine library
- [react-automata](https://medium.freecodecamp.org/patterns-for-using-react-with-statechart-based-state-machines-33e6ab754605) xstate patterns with react
- [UI complexity with state charts](https://medium.com/@carloslfu/tackling-ui-complexity-with-state-machines-b3f1eb6d1a97)
- [state machine cat](https://github.com/sverweij/state-machine-cat) draw state charts
- [state-viz](https://github.com/statecharts/xstate-viz)
- [rosmaro](https://rosmaro.js.org/) simple state machines with visualizer
- [📹intro to xstate](https://www.youtube.com/watch?v=73Ch_EL4YVc)
- [📹xstate and gatsby](https://www.youtube.com/watch?v=czi24DqUfSA&list=PLz8Iz-Fnk_eTpvd49Sa77NiF8Uqq5Iykx&index=2&t=175s)
- [gatsby using xstate](https://github.com/gatsbyjs/gatsby/pull/11897)