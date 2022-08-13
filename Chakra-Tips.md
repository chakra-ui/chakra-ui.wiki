## Tooltip and Fullscreen API

The fullscreen API narrows the DOM to the element that requested fullscreen. Because the Portal is appended to the `document.body` and the requesting element is within it, the tooltip doesn't show up (but it's the DOM)

To fix this, pass portal-specific props to the tooltip to tell it what element it should append to.

```jsx
<Tooltip label="should always be visible" portalProps={{ containerRef: ref }}>
    <Button onClick={fullscreenAction.toggle}>Toggle</Button>
</Tooltip>
```