# Interaction Quality Checklist — Code-Level Detection Patterns

## States Coverage Detection

### Loading states
Look for these patterns in components that fetch data:

**React/Next.js**:
```
useState.*loading|isLoading|isPending
useQuery.*isLoading|isFetching
Suspense|fallback=
Skeleton|Spinner|Loading
```

**If none found**: Flag "No loading state for data-fetching component"

### Empty states
Look for conditional rendering when data is empty:

```
\.length === 0|\.length == 0
isEmpty|!data|data\s*===?\s*null
"No .* found"|"No .* yet"|"Empty"
```

**Red flag**: Only checks `data && data.map(...)` with no else branch — means empty = blank.

### Error states
Look for error handling in data-fetching:

```
onError|isError|error\s*&&
ErrorBoundary|error-boundary
catch\s*\(|\.catch\(
toast\.(error|warning)|notification
```

**Red flag**: Empty `catch {}` or `catch(e) { console.log(e) }` — error swallowed, user sees nothing.

## Interactive Feedback Detection

### Hover states
In CSS/Tailwind, look for:
```
:hover|hover:|onMouseEnter
```
On buttons, links, cards, and any clickable elements. Flag interactive elements without hover.

### Focus states
```
:focus|:focus-visible|:focus-within|focus:|focus-visible:
```

**Critical red flag**:
```
outline:\s*none|outline:\s*0[^.]
```
Without a replacement focus style — this removes keyboard focus visibility entirely.

### Disabled states
For buttons that trigger async operations:
```
disabled={|:disabled|disabled:|isDisabled|isSubmitting
```
If a submit button has `onClick` but no disabled/loading logic, flag it.

## Keyboard Accessibility Detection

### Focus trap in modals
Look for dialog/modal components. They should have:
```
onKeyDown.*Escape|onEscapeKeyDown
focus-trap|FocusTrap|useFocusTrap
role="dialog"|aria-modal
createPortal|Portal
```

### Tab index issues
```
tabIndex="-1"   # OK for programmatic focus
tabIndex="[2-9]|[1-9]\d+"  # Bad — positive tabindex breaks natural order
```

### Skip navigation
```
skip.*content|skip.*nav|skip.*main
```
Should exist in the layout/shell component.

## Form UX Detection

### Labels
```
<label|htmlFor=|for=
aria-label=|aria-labelledby=
```
Inputs without associated labels are inaccessible.

### Validation patterns
```
onBlur.*valid|validate.*onBlur  # Good: validate on blur
onChange.*valid.*every           # Risky: validate on every keystroke
required|aria-required
aria-invalid|aria-describedby
```

### Error message placement
Look for error messages rendered near the input, not just at form top:
```
{error && <|{errors\.|formState\.errors
role="alert"|aria-live
```

## Responsive Detection

### Touch targets
Look for small clickable elements in mobile context:
```
w-[2-6]|h-[2-6]|p-1|p-0\.5   # Very small in Tailwind
width:\s*(1[0-9]|[0-9])px      # Under 20px
```
Minimum touch target: 44x44px.

### Viewport handling
```
@media|sm:|md:|lg:|xl:
useMediaQuery|useBreakpoint
overflow-x-hidden|overflow-hidden
```

### Mobile navigation
```
Hamburger|MenuIcon|Sheet|Drawer
MobileNav|mobile-nav|bottom-nav
```

## Animation Detection

### Reduced motion respect
```
prefers-reduced-motion|prefersReducedMotion
matchMedia.*reduced
```
If animations exist but no reduced-motion check, flag it.

### Duration reasonableness
```
duration-[4-9]\d\d|duration-\d{4}  # > 400ms in Tailwind — likely too slow
transition:\s*all                    # Animating everything — usually unintended
```

## Common Anti-patterns — Exact Code Signatures

| Pattern | Regex/Search | Severity |
|---------|-------------|----------|
| Outline removal | `outline:\s*(none\|0)[^.]` | Critical |
| Empty catch | `catch\s*\([^)]*\)\s*\{\s*\}` | High |
| Console-only error | `catch.*console\.(log\|error)` without user notification | High |
| Positive tabindex | `tabIndex="[1-9]` | High |
| Alert/confirm usage | `window\.(alert\|confirm\|prompt)` | Medium |
| Missing label | `<input` without preceding `<label` or `aria-label` | High |
| Link as button | `<a.*onClick.*preventDefault` | Medium |
| Button as link | `<button.*window\.location\|router\.push` | Medium |
