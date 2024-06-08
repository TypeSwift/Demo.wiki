# Goal

The goal is to minimize as much template code as possible. The ideal scenario is only having to declare state variables once, leaving our code handle the rest. I.e.

```ts
const [total, setTotal] = useState<number>(0); // ts
```

<p align="center"><strong>↑ ↓</strong></p>

```swift
@State var total: Double // swift
```

### Progress

- [ ] [React → Swift milestone](https://github.com/TypeSwift/Demo/wiki/Exploring-options-for-bidirectional-state-management#react--swift)
- [x] [Swift → React milestone](https://github.com/TypeSwift/Demo/wiki/Exploring-options-for-bidirectional-state-management#swift--react)
- [ ] [Combined Solution](https://github.com/TypeSwift/Demo/wiki/Exploring-options-for-bidirectional-state-management#combined--solution)

<p>&nbsp;</p>

# Current Setup

We have a variable, `total`, that we want to keep synchronized with Swift variable, `@State var total: Double`.

Let's start with introducing a basic setup for this functionality:

<p>&nbsp;</p>

## React → Swift

Using the following code, we will update the Swift state variable upon changes made to the React state variable.

### global.d.ts

Declare `total` [WKScriptMessageHandler](https://developer.apple.com/documentation/webkit/wkscriptmessagehandler) at global scope.

```ts
declare global {
  interface Window {
    webkit: {
      messageHandlers: {
        total: {
          postMessage: (value: number) => void;
        };
      };
    };
  }
}

export {};
```

### page.tsx

Notify WKScriptMessageHandler of update made to React state variable upon value change of `total`.

```tsx
import React, { useEffect, useState } from 'react';

const MyComponent: React.FC = () => {
  const [total, setTotal] = useState<number>(0);

  // on change of total, notify Swift of new value
  useEffect(() => {
    notifySwiftOfChange(total)
  }, [total]);
  
  const updateTotal = (newTotal: number) => {
    setTotal(newTotal);
  };

  // notify Swift of new value
  const notifySwiftOfChange = (value: number) => {
    if (window.webkit?.messageHandlers?.total) {
      window.webkit.messageHandlers.total.postMessage(value);
    } else {
      console.warn("Message handler 'total' is not available.");
    }
  };

  return (
    <div>
      <p>Total: {total}</p>
      <button onClick={() => updateTotal(total + 1)}>Increment</button>
    </div>
  );
};

export default MyComponent;
```

### Milestone Goal
Shrink this boilerplate code down to:

```tsx
const [total, setTotal] = useCustomState<number>(0);
```

<p>&nbsp;</p>

## Swift → React

Using the following code, we will update the React state variable upon changes made to the Swift state variable.

### page.tsx

```tsx
import React, { useEffect, useState } from 'react';

// declare exposed type
declare global {
  interface Window {
    updateTotal: (value: number) => void;
  }
}

const MyComponent: React.FC = () => {
  const [total, setTotal] = useState<number>(0);

  const updateTotal = (newTotal: number) => {
    setTotal(newTotal);
  };

  // expose function to browser
  useEffect(() => {
    window.updateTotal = updateTotal;
  }, []);

  return (
    <div>
      <p>Total: {total}</p>
      <button onClick={() => updateTotal(total + 1)}>Increment</button>
    </div>
  );
};

export default MyComponent;
```

### Milestone Goal
Shrink this boilerplate code down to a custom hook:

```tsx
useExpose(updateTotal);
```

- [x] Completed: see [useExpose.ts](https://github.com/TypeSwift/Demo/blob/main/ReactDemo/src/hooks/useExpose.ts)

<p>&nbsp;</p>

## Combined Solution

Not sure if any of this is possible; ideally, we're looking to satisfy at least one of two requirements: 

- Solutions that add a layer to vanilla React without affecting the underlying functionality
- Solutions that do not add any new lines of code

<p>&nbsp;</p>

**Potential solutions could include:**

### 1. Decorators

*Note: Decorators are limited in tsx.*

```tsx
@expose
const [total, setTotal] = useState<number>(0);

@expose
const updateTotal = (newTotal: number) => {
  setTotal(newTotal);
};
```

### 2. Custom Hooks

Point to `updateTotal` in the `useCustomState` hook declaration.

```tsx
const [total, setTotal] = useCustomState<number>(0, updateTotal);

const updateTotal = (newTotal: number) => {
  setTotal(newTotal);
};
```

### 3. Custom Types

`expose` would be equivalent to `const`, but with the functionality described above.

```tsx
expose [total, setTotal] = useState<number>(0);

expose updateTotal = (newTotal: number) => {
  setTotal(newTotal);
};
```