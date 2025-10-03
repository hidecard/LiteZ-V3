# LiteZ.js

A lightweight, reactive JavaScript framework for building web user interfaces, inspired by Vue.js and React.

## Features

- **Reactive State Management**: Automatic UI updates when state changes
- **Component System**: Reusable components with props and lifecycle hooks
- **Template Directives**: v-bind, v-if, v-for, v-model, etc.
- **Router**: Client-side routing with nested routes
- **Store**: Centralized state management with mutations and actions
- **Directives**: Custom directives for DOM manipulation
- **SSR Support**: Server-side rendering capabilities
- **Small Bundle Size**: Lightweight and performant

## Quick Start

### Installation

Include LiteZ.js in your HTML:

```html
<script src="LiteZ.js"></script>
```

### Basic Example

```html
<div id="app"></div>

<script>
const app = LiteZ.createApp({
  template: `
    <div>
      <h1>Count: {{ state.count }}</h1>
      <button @click="increment">Increment</button>
    </div>
  `,
  data: () => ({ count: 0 }),
  methods: {
    increment() {
      this.state.set('count', this.state.get().count + 1);
    }
  }
});

app.mount('#app');
</script>
```

## API Reference

### createApp(options)

Creates a new LiteZ application instance.

**Parameters:**
- `options` (Object): Application configuration
  - `template` (string|Function): Template string or render function
  - `data` (Function): Returns initial state object
  - `methods` (Object): Component methods
  - `computed` (Object): Computed properties
  - `on` (Object): Lifecycle hooks

**Returns:** App instance with `mount(selector)` method

### Reactive State

```javascript
const state = LiteZ.state({ count: 0 });

// Get current state
const current = state.get();

// Set new state
state.set('count', 1);
state.set({ count: 2, name: 'LiteZ' });

// Watch for changes
state.onChange((newState) => {
  console.log('State changed:', newState);
});
```

### Components

```javascript
LiteZ.component('my-component', {
  template: `
    <div>
      <h2>{{ props.title }}</h2>
      <button @click="greet">Greet</button>
    </div>
  `,
  props: {
    title: { type: String, required: true }
  },
  data: () => ({ message: 'Hello!' }),
  methods: {
    greet() {
      alert(this.state.get().message);
    }
  }
});

// Use in template
const app = LiteZ.createApp({
  template: '<my-component title="Welcome"></my-component>'
});
```

### Template Directives

#### v-if / show-when

```html
<div v-if="state.show">This shows conditionally</div>
<div show-when="state.visible">Alternative syntax</div>
```

#### v-for / repeat

```html
<ul>
  <li v-for="item in state.items" :key="item.id">
    {{ item.name }}
  </li>
</ul>
```

#### v-bind / :

```html
<div :class="state.dynamicClass" :style="state.dynamicStyle">
  Dynamic attributes
</div>
```

#### v-model

```html
<input v-model="state.inputValue" />
<textarea v-model="state.textValue"></textarea>
<select v-model="state.selectedValue">
  <option value="a">A</option>
  <option value="b">B</option>
</select>
```

#### Event Handlers (@)

```html
<button @click="increment">Click me</button>
<button @click.stop="handleClick">Stop propagation</button>
<button @click.prevent="handleSubmit">Prevent default</button>
```

### Router

```javascript
const router = LiteZ.router({
  '/': { component: 'home-component' },
  '/about': { component: 'about-component' },
  '/user/:id': {
    component: 'user-component',
    props: (params) => ({ userId: params.id })
  }
}, '#app');

router.go('/about');
```

### Store

```javascript
const store = LiteZ.store({
  state: { count: 0 },
  mutations: {
    increment(state) {
      state.count++;
    }
  },
  actions: {
    asyncIncrement({ commit }) {
      setTimeout(() => commit('increment'), 1000);
    }
  },
  getters: {
    doubleCount: (state) => state.count * 2
  }
});

// Use in component
const app = LiteZ.createApp({
  template: `
    <div>
      <p>Count: {{ store.state.get().count }}</p>
      <p>Double: {{ store.getters.doubleCount }}</p>
      <button @click="increment">Increment</button>
    </div>
  `,
  methods: {
    increment() {
      this.store.commit('increment');
    }
  }
});
```

### Lifecycle Hooks

```javascript
LiteZ.createApp({
  data: () => ({ /* initial state */ }),
  on: {
    beforeCreate() { /* ... */ },
    created() { /* ... */ },
    beforeMount() { /* ... */ },
    mount() { /* ... */ },
    beforeUpdate() { /* ... */ },
    update() { /* ... */ },
    updated() { /* ... */ },
    beforeDestroy() { /* ... */ },
    destroyed() { /* ... */ }
  }
});
```

### Custom Directives

```javascript
LiteZ.directive('focus', {
  mounted(el) {
    el.focus();
  }
});

// Use in template
<input v-focus />
```

### Server-Side Rendering

```javascript
// On server
const html = LiteZ.renderToString(componentInstance.template());
```

### Plugins

```javascript
const myPlugin = {
  install(LiteZ, options) {
    // Add custom functionality
    LiteZ.customMethod = () => { /* ... */ };
  }
};

LiteZ.use(myPlugin, { /* options */ });
```

## Advanced Features

### Computed Properties

```javascript
computed: {
  fullName() {
    const state = this.state.get();
    return `${state.firstName} ${state.lastName}`;
  }
}
```

### Watchers

```javascript
LiteZ.watch(source, callback);

// Watch reactive state
LiteZ.watch(state, (newVal, oldVal) => {
  console.log('State changed from', oldVal, 'to', newVal);
});

// Watch function
LiteZ.watch(() => state.get().count, (newCount) => {
  console.log('Count is now', newCount);
});
```

### Dependency Injection

```javascript
// Provide
LiteZ.provide('api', apiService);

// Inject
const api = LiteZ.inject('api');
```

### Lazy Loading

```javascript
LiteZ.lazy('async-component', () =>
  import('./components/AsyncComponent.js')
);
```

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see the [LICENSE](LICENSE) file for details.
