# React Native Best Practices — Recommendations for weechatRN

This document lists actionable recommendations for aligning weechatRN with
current React Native best practices. The codebase is already well-structured
with TypeScript strict mode, Redux Toolkit, FlashList, and Reanimated. The
items below focus on the remaining opportunities for improvement.

---

## 1. Convert Remaining Class Components to Functional Components + Hooks

**Files affected:** `Root.tsx`, `App.tsx`, `ConnectionSettings.tsx`,
`BufferContainer.tsx`, `BufferListItem.tsx`

Class components still work, but functional components with hooks are the
idiomatic modern pattern. Benefits:

- Simpler code with fewer lines and no `this` binding issues.
- Access to the hooks ecosystem (custom hooks, `useEffect` cleanup, etc.).
- Enables future adoption of React Compiler / React Forget for automatic
  memoization (React Compiler does not support class components).
- Consistent codebase — roughly 60% of components are already functional.

**Recommendation:** Migrate class components one at a time, starting with
leaf components like `BufferListItem` and working up to `Root`.

---

## 2. Replace `connect()` HOC with Redux Hooks

**Files affected:** `App.tsx`, `ConnectionSettings.tsx`,
`BufferContainer.tsx`

These files use the `connect()` / `ConnectedProps` pattern:

```tsx
const connector = connect(mapStateToProps, mapDispatchToProps);
type PropsFromRedux = ConnectedProps<typeof connector>;
export default connector(Component);
```

The modern equivalent uses `useAppSelector` and `useAppDispatch` directly,
which is already done in `BufferList.tsx`, `UploadSettings.tsx`, and others.

**Benefits:**
- Eliminates the HOC wrapper and `mapStateToProps` boilerplate.
- Better TypeScript inference without the `ConnectedProps` ceremony.
- Collocates data fetching with usage, making components easier to read.

---

## 3. Use `React.memo()` for Performance-Sensitive Functional Components

**Files affected:** `BufferLine.tsx`, `BufferListItem.tsx` (after migration)

Currently, class components rely on `PureComponent` for shallow-prop
comparison. After migrating to functional components, wrap them in
`React.memo()` to preserve the same optimization:

```tsx
const BufferLine = React.memo(function BufferLine(props: Props) {
  // ...
});
```

For list item renderers passed to FlashList/FlatList, `React.memo()` is
especially important because the list may re-render items whose props have
not changed.

---

## 4. Centralize Theming and Support Light/Dark Mode

**Current state:** Colors are hard-coded throughout StyleSheet definitions
(`#222`, `#2e3440`, `#333`, `#121212`, etc.) and inline styles.

**Recommendation:**
- Define a theme object (or use React Navigation's theming support) with
  named color tokens (`background`, `surface`, `text`, `accent`, etc.).
- Access colors via a `useTheme()` hook or React context.
- Support the system appearance preference via
  `useColorScheme()` from `react-native`.

This makes the app adaptable, reduces magic strings, and makes a future
light-mode or user-customizable theme feasible.

---

## 5. Add `ErrorBoundary` Components

**Current state:** Errors inside the render tree will crash the entire app
with a white screen. There are no `ErrorBoundary` components.

**Recommendation:**
- Add a top-level `ErrorBoundary` around the navigator to show a recovery
  screen instead of crashing.
- Add a per-buffer `ErrorBoundary` so a malformed message doesn't take down
  the entire chat view.

Libraries like `react-native-error-boundary` or a simple class component
with `componentDidCatch` work fine here. Expo's `expo-error-recovery` can
also restore state after a JS crash.

---

## 6. Replace `console.log` Error Swallowing with a Logging/Reporting Strategy

**Current state:** Several catch blocks do `console.log(e)`, which is
invisible in production builds.

```tsx
// connection.ts
try { transformToReduxAction(...) } catch (e) { console.log(e) }
```

**Recommendation:**
- Use a lightweight logger (e.g., `expo-logger` or a custom `logger`
  module) that can be silenced in production or forwarded to an error
  reporting service (Sentry, Bugsnag).
- At minimum, use `console.warn` or `console.error` for actual error
  conditions so they surface in LogBox during development.

---

## 7. Move Inline Styles to `StyleSheet.create()`

**Current state:** Some components compute styles inline during render:

```tsx
style={{ color: highlightColor, fontWeight: isHighlighted ? 'bold' : 'normal' }}
```

**Recommendation:** For truly dynamic values (e.g., colors from data), use
`useMemo` to cache the style object. For static conditional styles, pre-
define variants in `StyleSheet.create()` and select the right one. This
avoids creating a new style object on every render, which forces the bridge
to serialize it again.

---

## 8. Use `expo-secure-store` for Sensitive Data

**Current state:** Connection settings (including the relay password) are
persisted via `AsyncStorage`, which stores data as unencrypted plain text on
disk.

**Recommendation:** Store the password (and any other secrets) using
`expo-secure-store`, which uses the platform's keychain/keystore for
encrypted storage. Keep non-sensitive preferences in AsyncStorage.

---

## 9. Improve Accessibility (`a11y`)

**Current state:** Components do not appear to set accessibility props
(`accessibilityLabel`, `accessibilityRole`, `accessibilityHint`).

**Recommendation:**
- Add `accessibilityLabel` to interactive elements (buttons, inputs, list
  items).
- Set `accessibilityRole` on components (`button`, `link`, `header`,
  `text`).
- Mark decorative elements with `importantForAccessibility="no"`.
- Test with screen readers (VoiceOver on iOS, TalkBack on Android).

React Native's accessibility API is well-documented and the changes are
mostly additive.

---

## 10. Add Keyboard Handling for the Chat Input

**Current state:** `BufferContainer.tsx` has a `TextInput` for sending
messages. There is no explicit `KeyboardAvoidingView` or keyboard-aware
scroll handling visible.

**Recommendation:**
- Use `KeyboardAvoidingView` (with `behavior="padding"` on iOS) or the
  newer `react-native-keyboard-controller` library to ensure the input
  stays above the keyboard.
- Test on both platforms — Android and iOS handle the keyboard differently.
- Consider `keyboardDismissMode="interactive"` on the message list for a
  smoother chat UX.

---

## 11. Extract Custom Hooks for Reusable Logic

**Current state:** Components contain inline logic for concerns like
connection management, buffer fetching, and scroll tracking.

**Recommendation:** Extract focused custom hooks:

- `useWebSocketConnection(config)` — manages connect/disconnect lifecycle.
- `useBufferScroll(ref)` — tracks scroll position, exposes "at bottom" state.
- `useNotificationHandler()` — encapsulates notification setup and deep-link
  handling.

Custom hooks improve testability (hooks can be tested with
`renderHook()`), reuse, and readability.

---

## 12. Tighten ESLint Rules for React Native

**Current state:** ESLint v9 flat config is set up, but specific React
Native lint rules were not observed.

**Recommendation:** Add:
- `eslint-plugin-react-hooks` (enforce Rules of Hooks and exhaustive deps).
- `eslint-plugin-react-native` (catch common RN issues like unused styles,
  raw text outside `<Text>`, etc.).
- Enable the `react-hooks/exhaustive-deps` rule as `"warn"` or `"error"`.

---

## 13. Improve Test Coverage and Testing Patterns

**Current state:** Tests exist for stores, listeners, and several UI
components. Tests use a custom `render` with a Redux provider — a good
pattern.

**Recommendations:**
- Add integration tests for the connection flow (WebSocket → Redux actions →
  UI updates) using `jest-websocket-mock` or similar.
- Add snapshot or visual regression tests for `BufferLine` with various
  Weechat color/format codes.
- Test error and edge-case paths (auth failure, socket drop, malformed
  messages).
- Consider adding `@testing-library/react-native`'s `screen` queries for
  more readable assertions.

---

## 14. Adopt the New Architecture (Fabric / TurboModules)

**Current state:** React Native 0.81 supports the New Architecture but the
app does not appear to opt in explicitly.

**Recommendation:**
- Verify all third-party native modules support the New Architecture
  (FlashList, Reanimated, Gesture Handler all do as of current versions).
- Enable Fabric renderer and TurboModules for synchronous native calls and
  improved rendering performance.
- Expo SDK 54 supports the New Architecture — follow Expo's migration guide.

---

## 15. Remove `redux-thunk` If Unused

**Current state:** `redux-thunk` is listed as a dependency, but the codebase
appears to use Redux Toolkit's listener middleware for async side effects
instead of thunks.

**Recommendation:** If no thunks are dispatched, remove `redux-thunk` from
`package.json` and ensure it is not included in the middleware chain. Redux
Toolkit includes thunk middleware by default, so explicitly removing it from
the middleware config reduces bundle size slightly and clarifies the
architecture.

---

## Summary — Priority Matrix

| Priority | Recommendation | Effort | Impact |
|----------|----------------------------------------------|--------|--------|
| High     | 8. Secure store for passwords                | Low    | High   |
| High     | 5. Add ErrorBoundary components              | Low    | High   |
| High     | 6. Replace console.log error swallowing      | Low    | Medium |
| High     | 9. Accessibility labels and roles            | Medium | High   |
| Medium   | 1. Convert class → functional components     | Medium | Medium |
| Medium   | 2. Replace connect() with Redux hooks        | Medium | Medium |
| Medium   | 3. React.memo() for list items               | Low    | Medium |
| Medium   | 4. Centralized theme / dark-light mode       | Medium | Medium |
| Medium   | 10. Keyboard handling for chat input          | Low    | Medium |
| Medium   | 12. Tighten ESLint rules                     | Low    | Medium |
| Low      | 7. Move inline styles to StyleSheet          | Low    | Low    |
| Low      | 11. Extract custom hooks                     | Medium | Medium |
| Low      | 13. Improve test coverage                    | Medium | Medium |
| Low      | 14. Adopt New Architecture (Fabric)          | High   | Medium |
| Low      | 15. Remove unused redux-thunk                | Low    | Low    |
