The goal is to minimize as much template code as possible. The ideal scenario is only having to declare state variables once, leaving our code handle the rest. I.e.

```ts
const [total, setTotal] = useState<number>(0); // ts
```

<p align="center"><strong>↑ ↓</strong></p>

```swift
@State var total: Double // swift
```

# Current Setup

We have a variable, `total`, that we want to keep synchronized with Swift variable, `@State var total: Double`.

Let's start with introducing a basic setup for this functionality:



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

## Swift → React

Using the following code, we will update the React state variable upon changes made to the Swift state variable.

### page.tsx

```tsx
import React, { useEffect, useState } from 'react';

declare global {
  interface Window {
    // declare exposed type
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