# surf: rules for AI coding agents

## Option menus

This rule applies to every `<select>` and every custom dropdown trigger:

- Never leave the caret tight against the right edge. Keep clear space between the caret and the right border, at least the caret's own width (about 10px).
- Reserve enough `padding-inline-end` for the caret, that space, and a visible gap before the caret, so that long selected text never touches or overlaps it. Cut long text with an ellipsis before the caret.
- Check it with the longest option at a narrow width.
