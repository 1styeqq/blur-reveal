# blur-reveal

focus reveal for react. the block starts blurred and sharpens while each word rises a little. built on gsap and scrolltrigger.

## what you need

- react
- gsap (with the ScrollTrigger plugin)

## use it

copy the `src/` folder into your project, then:

```jsx
import BlurReveal from "./BlurReveal.jsx";

<BlurReveal text="a quiet sentence that comes into focus." tagName="p" blur={10} start="top 85%" />
```

## props

- `text`: the string to reveal. children work too when they are a plain string.
- `tagName`: element to render, default `p`.
- `blur`: starting blur in px, default `10`.
- `stagger`, `duration`, `start`: gsap timing.

## notes

- the blur runs on the whole element. on long text it costs more paint than the other reveals. use it for short blocks.
- with `prefers-reduced-motion`, the text shows at once.

## license

mit
