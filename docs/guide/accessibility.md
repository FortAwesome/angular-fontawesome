# Accessible icons

These examples use an [explicit reference](../usage/explicit-reference.md) to the `faUser` icon.

## Icons next to text

When the visible text already describes the action, keep the icon decorative.
The `a11yRole` input sets the role of the generated SVG. For example, use
`presentation` to indicate that the icon adds no information of its own.

```html
<button type="button">
  <fa-icon [icon]="faUser" a11yRole="presentation" />
  View profile
</button>
```

## Icon-only buttons

Give the button an accessible name that describes its action. You can also
set the icon's `title` input to show a tooltip on hover.

```html
<button type="button" aria-label="View profile">
  <fa-icon [icon]="faUser" title="View profile" />
</button>
```

Keep the label on the button even when you provide a title. Someone navigating
by keyboard or touch may never see the tooltip. If the icon conveys information
outside a control, include the same information in text alongside it.
