# Proposal: add declarative scroll commands to [HTMLButtonElement](https://html.spec.whatwg.org/multipage/form-elements.html#attr-button-command)

> This repository is a fork of [Daniil Sakhapov's original explainer](https://github.com/danielsakhapov/declarative-scroll-commands-for-html-explainer).

### Summary

This proposal introduces a set of new `command` values for the `HTMLButtonElement` to declaratively control the scroll position of a target element. This allows authors to create custom scrolling UI without requiring JavaScript, improving accessibility and simplifying implementation.

### Problem & use cases

Authors frequently build custom components that contain a scrollable region, such as:

* A vertically scrolling list of items within a modal.
* A horizontal scrolling list of products or images.
* A 2D scrolling area for a map or canvas.

These components almost always require custom "Next," "Previous," "Up," or "Down" buttons. Currently, authors must write JavaScript to wire these buttons up. This proposal moves this common, repetitive behavior into the platform, making it declarative, robust, and accessible by default.

### Proposed solution

The proposal is to add eight new enumerated values to the `command` attribute on `HTMLButtonElement`. These commands would be paired with the `commandfor` attribute, which targets the `id` of the scroll container.

#### Proposed command values

* **Physical directions:**
    * `page-up`
    * `page-down`
    * `page-left`
    * `page-right`
* **Logical directions:**
    * `page-block-start`
    * `page-block-end`
    * `page-inline-start`
    * `page-inline-end`

#### Example usage

Here is how an author could implement a common horizontal scroller:

```html
<style>
  #my-scroller {
    display: flex;
    overflow-x: auto;
    width: 300px;
    scroll-snap-type: x mandatory;
  }
  #my-scroller > div {
    min-width: 300px;
    scroll-snap-align: center;
  }
</style>

<div id="my-scroller">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
</div>

<button command="page-inline-start" commandfor="my-scroller">previous</button>
<button command="page-inline-end" commandfor="my-scroller">next</button>
```

### Proposed behavior

* **Action:** When a button with a `page-*` command is invoked, it scrolls the element referenced by its `commandfor` attribute.
* **Scroll amount:** The command scrolls the container by **one "page"** in the specified direction. This behavior should mimic the platform's default action for a PageUp/PageDown keypress on that container (i.e., scroll by the visible viewport dimension, minus a small overlap).
* **Scroll snapping:** The scrolling action **must** respect the target element's `scroll-snap` properties. The expected behavior is that the command scrolls by approximately one page and then settles on the nearest valid snap point in the direction of the scroll. It should *not* be defined as "scroll to the next/previous snap point," as this would be problematic for scrollers with many small snap items.
* **Targeting:** In this initial proposal, the `commandfor` attribute is **required** and must reference the `id` of the element to be scrolled.

### Known keyboard experience limitation

This proposal is not designed to address a known accessibility problem with the keyboard interaction model of scroll areas that contain focusable elements.
The problem is that the <kbd>Tab</kbd> sequence can create unexpected and frustrating scrolling when focus moves from the scroller or scroll button to a focusable element that is at the start or end of the scroll container.

Example:
1. A 'Next Card' button is located just before its scroll target in the focus order.
2. The scroll area shows 1 card at a time and each card contains 3 focusable elements.
3. User presses "Next Card' 10 times, so card 11 is visible.
4. User presses <kbd>Tab</kbd> expecting focus to move to the first focusable element in Card 11.
5. Focus instead moves to the first focusable element in card 1, forcing the user to press <kbd>Tab</kbd> another 29 times to get back to the expected location.

The inverse experience is also possible when using <kbd>Shift</kbd>+<kbd>Tab</kbd> to move backward into the scroll area.

One remedy for use cases that present this type of UX challenge is to use a different component design.
For example, in this [APG example of an image Carousel](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/examples/carousel-2-tablist/#ex_label),
content that would be outside the viewport is removed from the layout tree with `display:none`, removing it from the <kbd>Tab</kbd> sequence and accessibility tree.

### Design rationale (summary from [Open UI CG discussion](https://github.com/openui/open-ui/issues/1220))

* **Why new command names instead of a functional syntax?**
    An initial idea, `command="scroll(down)"`, was rejected. The group felt this "looks like code" and preferred simple, declarative keywords.
* **Why not `command="scroll"` with a `value` attribute (e.g., `value="down"`)?**
    This was deemed semantically incorrect. The `value` attribute (as used in `dialog.close(value)`) is intended to pass "raw data," not to define the *type* of action being performed.
* **Why "page" scrolling?**
    This maps to a well-understood, existing keyboard interaction (PageUp/PageDown). Other magnitudes (e.g., "scroll-to-top") were deferred to keep the initial proposal simple.
* **Why include both logical and physical directions?**
    Logical directions (`block-start`, `inline-end`, etc.) are essential for internationalization, RTL layouts, and vertical writing modes. Physical directions are included for consistency with CSS and to handle simple cases.

### Future considerations (out of scope for this initial proposal)

1. **Implicit targeting:** A mechanism for a command invoker to automatically target its "nearest ancestor scroll container" if the `commandfor` attribute is omitted.
2. **More functionality:** More commands (e.g. scroll-to-top) + value-based scrolling.

### Proposed accessibility & keyboard interaction

This proposal standardizes declarative scrolling by moving state management from custom scripts to the browser engine. To ensure these scroll experiences are accessible by default, the following behaviors are required.

#### Implicit aria-controls relationship

The commandfor attribute creates a relationship between the button and its target scroll container. When the target has an accessible name, the browser exposes the relationship to assistive technology by mapping commandfor="ID" to the aria-controls relationship.

**Note:**
1. Authors can prevent the browser from mapping `commandfor` to `aria-controls` by specifying `aria-label=""` on the target.
2. If the target element has a role that prohibits naming, e.g., `paragraph`, the browser will not auto-map the `aria-controls` relationship.
3. If the author does not explicitly name the target or specify `aria-label=""`, the browser generates a name for the target as described in [implicit semantics for the target container](#target-semantics).

<a name="target-semantics"></a>
#### Implicit target container semantics

If the author does not provide an accessible name for the target element, the browser generates an accessible name for the target and may also give it a role of `group` based on the type of the target element, the writing mode, and the `command` actions of all scroll buttons referencing the target. For example:

```html
<div id="my-scroller">
  ...
</div>
<button command="page-inline-start" commandfor="my-scroller">Previous</button>
<button command="page-inline-end" commandfor="my-scroller">Next</button>
```

Assuming `horizontal-tb` writing mode, the "my-scroller" `<div>` would have:
* `aria-label="Horizontal Scroll Area"`
* `role="group"`

The following table specifies conditions where the browser applies semantics to the target container. Note that this table shows only the values that would be used when the writing mode is `horizontal-tb`.

Attribute|Conditions|Browser-Applied Value
---|---|---
role|Implicit role of target is `generic`|group
aria-label|role of target allows naming and author does not declare accessible name for target and button commands are any of page-block-*, page-up, page-down and none of page-inline-*, page-left, page-right|Vertical Scroll Area
aria-label|role of target allows naming and author does not declare accessible name for target and button commands are any of page-inline-*, page-left, page-right and none of page-block-*, page-up, page-down|Horizontal Scroll Area
aria-label|role of target allows naming and author does not declare accessible name for target and button commands include both one of page-inline-*, page-left, page-right and one of page-block-*, page-up, page-down|Two Dimensional Scroll Area

Other writing modes (`vertical-rl`, `vertical-lr`, `sideways-rl`, and `sideways-lr`) will require similar tables that account for their respective inline and block directions.

**Note:** in the event multiple scroll containers have the same generated name, it is assumed authors are responsible for determining whether generated names need to be overridden to give the containers distinct names.

#### Implicit button naming

If the author does not provide an accessible name for a scroll button, the browser generates a name for the button based on the command action, text direction, writing mode, and target container name. For example:

```html
<div id="my-scroller">
  ...
</div>
<button command="page-inline-start" commandfor="my-scroller"><svg>...</svg></button>
<button command="page-inline-end" commandfor="my-scroller"><svg>...</svg></button>
```

Assuming writing mode is `horizontal-tb` and text direction is `ltr`, and applying the name and role calculation for the target as described in [implicit semantics for the target container](#target-semantics), the browser would apply the following semantics:
1. On the "my-scroller" `<div>`:
    * `aria-label="Horizontal Scroll Area"`
    * `role="group"`
2. On the `<button>` with action `page-inline-start`: `aria-label="Page Left Horizontal Scroll Area"`
3. On the `<button>` with action `page-inline-end`: `aria-label="Page Right Horizontal Scroll Area"`

The following table shows how names would be composed when the writing mode is `horizontal-tb`. Note that the CONTAINER_NAME would be omitted from the button name if the accessible name of the target is null or empty.

   Command|LTR accName|RTL accName
   ---|---|---
`page-up`|Page Up [CONTAINER_NAME]|Same as LTR
`page-block-start`|Page Up [CONTAINER_NAME]|Same as LTR
`page-down`|Page Down [CONTAINER_NAME]|Same as LTR
`page-block-end`|Page Down [CONTAINER_NAME]|Same as LTR
`page-left`|Page Left [CONTAINER_NAME]|Same as LTR
`page-inline-start`|Page Left [CONTAINER_NAME]|Page Right [CONTAINER_NAME]
`page-right`|Page Right [CONTAINER_NAME]|Same as LTR
`page-inline-end`|Page Right [CONTAINER_NAME]|Page Left [CONTAINER_NAME]

Other writing modes (`vertical-rl`, `vertical-lr`, `sideways-rl`, and `sideways-lr`) will require similar tables that account for their respective inline and block directions.

In the event multiple scroll buttons have the same generated name, it is assumed authors are responsible for determining whether generated names need to be overridden to give the buttons distinct names.

#### State management and styling

One of the primary benefits of this declarative approach is automatic state synchronization.

* Boundary detection: When a scroller cannot be moved further in the associated direction, the corresponding button stays focusable, but activating it does nothing, and the browser exposes it to assistive technology as disabled (the same as `aria-disabled="true"`). The browser does not add an `aria-disabled` attribute to the DOM.
* Why not HTML's disabled state: The browser can't give the button the same behavior as the HTML `disabled` attribute, because a disabled button can't be focused. If the focused button became disabled when the scroller reached its end, the keyboard user would lose their focus point, possibly disruptively.
* Styling: Some authors will want to style these browser-deactivated buttons, which requires a way to select them. One option under discussion is a new general pseudo-class, such as `:softdisabled`; see [openui/open-ui#1556](https://github.com/openui/open-ui/issues/1556). Another option is a scroll-button-specific pseudo-class, such as `:scrolldisabled`.

If these scroll buttons ship before such a pseudo-class, authors who want to style browser-deactivated buttons will unfortunately have to track the scroll position with script. For example, for a `horizontal-tb` scroller (LTR or RTL), this script adds or removes a class on the scroller for each end of the inline axis:

```js
const el = document.getElementById('my-scroller');
function updateEdges() {
  const pos = Math.abs(el.scrollLeft);
  el.classList.toggle('at-inline-start', pos < 1);
  el.classList.toggle('at-inline-end', pos + el.clientWidth >= el.scrollWidth - 1);
}
el.addEventListener('scrollend', updateEdges);
updateEdges(); // set the initial state
```

The buttons can then be styled from the scroller's class:

```css
#my-scroller.at-inline-start ~ button[command="page-inline-start"],
#my-scroller.at-inline-end   ~ button[command="page-inline-end"] {
  opacity: 0.4;
}
```

#### Screen reader announcements

Accurate, valid scroll button labels are very likely to give non-visual screen reader users the impression that activating the button will change the content that is available to them. However, the content in the target scroll container is always in the accessibility tree, so activating a scroll button will not create any changes that could be perceived by a non-visual screen reader user. Those users would generally expect changes to the content and would then spend time attempting to discover changes when there are none to discover.

A button that is functioning correctly but appears to be broken creates serious user experience problems. Thus, it is important to help non-visual users understand what activating the button is doing and what it is not doing. Helping non-visual users understand that the content available to them is not changing as a result of activating the button should reduce the likelihood that users will think the page is broken.

The proposal for achieving this is to provide an informative announcement via the ariaNotify API when a scroll button is activated. The objective of the announcement is to help non-visual users understand what has changed, and very importantly, what has not changed. 

The format of the announcement string is:
>Visible [horizontal|vertical] scroll [of CONTAINER_NAME] changed to x%. The screen reader view did not change.

If the target container does not have a name, the name token would be omitted from the announcement string.

For example, a page-block-end command for a target with an accessible name "Document Preview" that changed the vertical scroll position to 25% would generate the following announcement:

>Visible vertical scroll of Document Preview changed to 25%. The screen reader view did not change.

In the event that an author needs to override this default behavior, authors would have two ways of telling browsers not to make the automatic announcements:

1. Declare `aria-live="off"` on the button.
2. Declare `aria-live` with any value on the scroll container.
