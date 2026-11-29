---
name: disable-zoom
description: Disable all browser zooming (pinch zoom, mid-scroll pinch zoom, double-tap zoom, trackpad zoom, and iOS input focus zoom) across iOS Safari, Android browsers, and desktop trackpads using app-shell scroll isolation, universal touch-action pan-y, viewport constraints, and capture-phase window listeners. Use when the user asks to disable or lock zooming on a site, fix iOS input focus zoom, or stop mid-scroll pinch zoom on mobile.
---

# Disable Zoom

Locks browser scaling across iOS Safari, Android browsers, and desktop trackpads while preserving smooth vertical scrolling and compact input typography.

## Why Partial Fixes Fail

1. **Viewport meta tags alone fail on iOS Safari**: iOS 10+ ignores `user-scalable=no` for manual pinch zoom, though `maximum-scale=1` still prevents automatic zoom when focusing inputs smaller than `16px`.
2. **`touch-action` is not inherited**: Applying `touch-action` only to `html` and `body` leaves child elements at `auto`. Under WebKit Bug 252665, child elements with `overflow` (`overflow-y: auto`) ignore parent `touch-action` and re-enable pinch zoom unless `touch-action` is declared directly on them.
3. **`touch-action: manipulation` permits pinch zoom**: CSS `manipulation` (`touch-manipulation` in Tailwind) is shorthand for `pan-x pan-y pinch-zoom`. Never place it on inputs or containers when zoom must be blocked.
4. **`touch-action: none` on `html` or `body` kills scrolling**: Browsers compute effective touch action as the intersection of `touch-action` across the touched element and every ancestor up to the scroll root. Setting `none` on `html` or `body` prevents descendant scroll containers from scrolling on Android Chrome.
5. **Root document scrolling enables mid-scroll pinch zoom on iOS**: When `html` or `body` is the scroll container, iOS Safari activates its native page `WKScrollView` pan recognizer on a single-finger scroll, marks subsequent `touchmove` events `cancelable: false`, and allows a second finger placed mid-scroll to trigger page pinch zoom. Pinning `html` and `body` and scrolling inside an inner `#app-scroll` wrapper prevents the root `WKScrollView` from entering a scroll state.

## Implementation Steps

### 1. Lock Viewport Metadata

In Next.js App Router (`app/layout.tsx`), export `viewport` with `maximumScale: 1` and `userScalable: false`:

```ts
import type { Viewport } from "next";

export const viewport: Viewport = {
  width: "device-width",
  initialScale: 1,
  maximumScale: 1,
  userScalable: false,
};
```

For plain HTML, use:

```html
<meta
  name="viewport"
  content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no"
/>
```

### 2. Lock the Root Shell and Enforce `touch-action: pan-y` (`app/globals.css`)

Apply `touch-action: pan-y` in `@layer base` across `*, *::before, *::after`, lock `html` and `body` as a fixed shell, and move scrolling plus `scrollbar-gutter: stable` into `.app-scroll`:

```css
@layer base {
  *,
  *::before,
  *::after {
    touch-action: pan-y;
  }

  html,
  body {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    margin: 0;
    overflow: hidden;
    overscroll-behavior: none;
    touch-action: pan-y;
  }

  body {
    text-rendering: geometricPrecision;
    font-optical-sizing: auto;
  }
}

.app-scroll {
  height: 100%;
  width: 100%;
  overflow-x: clip;
  overflow-y: auto;
  overscroll-behavior-y: contain;
  scrollbar-gutter: stable;
  touch-action: pan-y;
  -webkit-overflow-scrolling: touch;
}
```

- Because `@layer utilities` has higher cascade priority than `@layer base` in Tailwind CSS v4, interactive `<canvas>` or drag surfaces using `touch-none` still receive `touch-action: none`.
- If a specific widget requires horizontal scrolling, apply `touch-pan-x` (never `touch-manipulation`) on that container alone.

### 3. Add Capture-Phase Window Listeners (`components/DisablePinchZoom.tsx`)

Create a client component that intercepts Safari gesture events, multi-touch events, Safari `event.scale` changes, and desktop trackpad `ctrlKey` wheel events on `window` in the capture phase with `passive: false`:

```ts
"use client";

import { useEffect } from "react";

type SafariTouchEvent = TouchEvent & { scale?: number };

export function DisablePinchZoom() {
  useEffect(() => {
    const preventGesture = (event: Event) => {
      if (event.cancelable) {
        event.preventDefault();
      }
    };

    const preventMultiTouch = (event: SafariTouchEvent) => {
      const isPinch =
        event.touches.length > 1 ||
        (event.scale !== undefined && event.scale !== 1);
      if (isPinch && event.cancelable) {
        event.preventDefault();
      }
    };

    const preventWheelZoom = (event: WheelEvent) => {
      if (event.ctrlKey && event.cancelable) {
        event.preventDefault();
      }
    };

    const listenerOptions: AddEventListenerOptions = {
      passive: false,
      capture: true,
    };

    window.addEventListener("gesturestart", preventGesture, listenerOptions);
    window.addEventListener("gesturechange", preventGesture, listenerOptions);
    window.addEventListener("gestureend", preventGesture, listenerOptions);
    window.addEventListener("touchstart", preventMultiTouch, listenerOptions);
    window.addEventListener("touchmove", preventMultiTouch, listenerOptions);
    window.addEventListener("wheel", preventWheelZoom, listenerOptions);

    return () => {
      window.removeEventListener("gesturestart", preventGesture, { capture: true });
      window.removeEventListener("gesturechange", preventGesture, { capture: true });
      window.removeEventListener("gestureend", preventGesture, { capture: true });
      window.removeEventListener("touchstart", preventMultiTouch, { capture: true });
      window.removeEventListener("touchmove", preventMultiTouch, { capture: true });
      window.removeEventListener("wheel", preventWheelZoom, { capture: true });
    };
  }, []);

  return null;
}
```

### 4. Mount Shell and Listeners in Root Layout (`app/layout.tsx`)

```ts
import { DisablePinchZoom } from "@/components/DisablePinchZoom";

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body className="antialiased">
        <DisablePinchZoom />
        <div id="app-scroll" className="app-scroll">
          {children}
        </div>
      </body>
    </html>
  );
}
```

### 5. Adapt Page Wrappers, Nested Scrollers, Scroll Listeners, and Inputs

1. **Page wrappers**: Replace `min-h-dvh` with `min-h-full` on top-level page containers inside `#app-scroll` so single-screen pages match `100%` of `#app-scroll` without phantom vertical overflow from mobile browser toolbar changes.
2. **Nested scroll containers (drawers, modals, panels)**: Always apply `touch-pan-y overscroll-y-contain` directly on elements with `overflow-y-auto` or `overflow-y-scroll`:

```tsx
<div className="h-full w-full touch-pan-y overflow-y-auto overscroll-y-contain">
  {children}
</div>
```

3. **Window scroll hooks**: Any component reading `window.scrollY` or attaching a `scroll` listener to `window` (for sticky/shrinking headers or scroll-spy effects) must target `#app-scroll` and read `scrollTop`:

```ts
useEffect(() => {
  const scrollTarget = document.getElementById("app-scroll");
  const getScrollY = () => (scrollTarget ? scrollTarget.scrollTop : window.scrollY);
  lastScrollY.current = getScrollY();

  const handleScroll = () => {
    const currentY = getScrollY();
    // Handle scroll direction or offset changes here.
    lastScrollY.current = currentY;
  };

  const listenerTarget: EventTarget = scrollTarget ?? window;
  listenerTarget.addEventListener("scroll", handleScroll, { passive: true });
  return () => listenerTarget.removeEventListener("scroll", handleScroll);
}, []);
```

Note: `window.addEventListener("scroll", handler, true)` (with `capture: true`) already observes `#app-scroll` scroll events because scroll events are captured along the ancestor chain.

4. **Form inputs (`<input>`, `<textarea>`, `<select>`)**: Use `touch-pan-y` instead of `touch-manipulation`. With `maximumScale: 1` set in `viewport`, compact font sizes such as `13px` stay intact without triggering iOS focus auto-zoom. If a project cannot restrict `maximumScale: 1` globally, set mobile input font size to at least `16px`.

```tsx
<input
  type={type}
  name={name}
  value={value}
  onChange={(e) => onChange?.(e.target.value)}
  className="body-xs h-[34px] w-full shrink-0 touch-pan-y overflow-clip rounded-[4px] bg-background-tertiary p-2 text-content-secondary outline-none"
/>
```

## Verification Checklist

1. Build the production CSS and confirm `*,:before,:after{touch-action:pan-y}` precedes `.touch-none{touch-action:none}` and `.app-scroll` includes `touch-action:pan-y` and `overscroll-behavior-y:contain`.
2. On a physical iOS Safari device and an Android Chrome device, verify:
   - Stationary two-finger pinch does not zoom.
   - Starting a vertical scroll, holding one finger down, and pinching with a second finger does not zoom.
   - Double-tapping text, buttons, or inputs does not zoom.
   - Scrolling inside nested `overflow-y-auto` drawers works smoothly without zooming or chaining to the page.
   - Focusing `<input>` and `<textarea>` elements keeps the viewport at `1x` scale without horizontal shift.
