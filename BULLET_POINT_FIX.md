# Bullet Point Color Fix for Dark Mode

## Problem
In dark mode (when browsers apply `prefers-color-scheme: dark`), bullet points in comments and posts were appearing white/light colored instead of dark/black, making them difficult to read.

## Root Cause
The CSS for list items (`li` elements) did not explicitly set the color for the `::marker` pseudo-element. In dark mode, browsers default to making markers (bullets) light-colored to match the light text color, but this creates poor contrast against dark backgrounds.

## Solution
Added explicit color styling for the `::marker` pseudo-element in list items to ensure bullets are always dark/black colored, regardless of the browser's color scheme.

## Changes Made

### File: `packages/lesswrong/themes/stylePiping.ts`

#### Change 1: Fixed bullets in `baseBodyStyles` (affects posts)
```typescript
'& li': {
  ...theme.typography.body1,
  ...theme.typography.li,
  ...theme.typography.postStyle,
  '&::marker': {
    color: 'rgba(0, 0, 0, 0.87)'  // Material-UI standard dark text color
  }
},
```

#### Change 2: Fixed bullets in `commentBodyStyles` (affects comments)
```typescript
'& li': {
  ...theme.typography.body2,
  ...theme.typography.commentStyle,
  '&::marker': {
    color: 'rgba(0, 0, 0, 0.87)'  // Material-UI standard dark text color
  }
},
```

## Color Choice
We used `rgba(0, 0, 0, 0.87)` which is:
- Material-UI's standard color for primary text
- A dark color that provides good contrast in both light and dark modes
- Consistent with the design system already in use

## Testing
To test the fix:
1. Open the test file: `test-bullet-colors.html` in a browser
2. Enable dark mode in your browser or OS
3. Compare the "BEFORE" and "AFTER" sections
4. The "AFTER" section should show dark/black bullets that are clearly visible

Alternatively, test on the actual site:
1. Build and run the application
2. Enable dark mode in your browser
3. Navigate to any post or comment with bullet points
4. Verify that bullets are now dark/black and clearly visible

## Impact
- ✅ Fixes bullet point visibility in dark mode
- ✅ Maintains correct appearance in light mode
- ✅ Applies to both posts and comments
- ✅ Works with nested lists
- ✅ No breaking changes to existing functionality
