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
    - communications, update UI, etc.

research: onDone, onError, onEntry, onExit

```js
      loading: {
        onEntry: 'clearCounter',
        invoke: {
          id: 'getData',
          src: 'getData',
          onDone: {
            target: 'idle',
            actions: 'updateData'
          },
          onError: {
            target: 'error',
            actions: 'updateErrMsg'
          }
        }
      }
```


- [react-automata](https://medium.freecodecamp.org/patterns-for-using-react-with-statechart-based-state-machines-33e6ab754605) xstate patterns with react
- [UI complexity with state charts](https://medium.com/@carloslfu/tackling-ui-complexity-with-state-machines-b3f1eb6d1a97)
- [state machine cat](https://github.com/sverweij/state-machine-cat) draw state charts
- [state-viz](https://github.com/statecharts/xstate-viz)
- [rosmaro](https://rosmaro.js.org/) simple state machines with visualizer
- [📹intro to xstate](https://www.youtube.com/watch?v=73Ch_EL4YVc)
- [📹xstate and gatsby](https://www.youtube.com/watch?v=czi24DqUfSA&list=PLz8Iz-Fnk_eTpvd49Sa77NiF8Uqq5Iykx&index=2&t=175s)
- [gatsby using xstate](https://github.com/gatsbyjs/gatsby/pull/11897)