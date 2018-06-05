The [Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components) (v1) definition is built mainly from two W3C specifications:

* Custom Elements
* Shadow DOM

### Custom Elements
Creating a simple Custom Element, using ES2015 template literal to generate the component structure:

```javascript
// hello-ce.js
class Hello extends HTMLElement {
  // Lifecycle event invoked when the element in appended in a DOM node
  connectedCallback(){
    this.innerHTML = `<p>Hello Bitrock!</p>`;
  }
}

// Custom elements tag name MUST have a dash in between
customElements.define('hello-element', Hello);
```
beware that the Custom Elements registry is a **global** entity for the current domain, so you must pay attention to not register two different elements with the same tag name, check the styleguide for a related solution.

then in .html file you simply use it like a regular tag:

```html
<!-- page.html -->
<script src="hello-ce.js"></script>

<hello-element></hello-element>
```

### Adding attributes
You can easily read an external attributes, but changes to them will not be observed.

```javascript
// hello-ce.js
class Hello extends HTMLElement {
  connectedCallback(){
    const name = this.getAttribute('name') || 'Bitrock';

    this.innerHTML = `<p>Hello ${name}!</p>`
  }
}
```
```html
<!-- page.html -->
<hello-element name="Databiz"></hello-element>
```

### Observing attributes
There is the possibility to observe attribute changes and trigger a reaction, like re-rendering the component template, but it will not be efficient on a larger scale.

```javascript
// hello-ce.js
class Hello extends HTMLElement {
  // Define the attributes you want to observe (good for performance)
  static get observedAttributes() { 
    return ['name']; 
  }

  _render(name = 'Bitrock'){
    this.innerHTML = `<p>Hello ${name}!</p>`
  }
  
  // Lifecycle event invoked each time an observed attribute changes
  attributeChangedCallback(name, oldValue, newValue) {
    this._render(newValue);
  }

  connectedCallback(){
    const name = this.getAttribute('name');
    this._render(name);
  }

}
```

### Shadow DOM
Adding the Shadow DOM is not a required step, but gives you the ability to have an isolated DOM node in your page and to let you nest elements from the end-user side.

```javascript
// hello-shadow.js
class Hello extends HTMLElement {
  constructor(){
    super();
    
    // Creating the Shadow DOM node
    // 'open': consumer of the component can access the Shadow DOM via the 'shadowRoot' object
    // 'closed': consumer of the component can't access the Shadow DOM
    this.SD = this.attachShadow({ mode: 'open' }); 
  }
  
  connectedCallback(){
    // The <slot> element is where elements added from the markup will be injected in the Shadow DOM
    // <style> defined in the Shadow DOM will not be applied to the parent document
    this.SD.innerHTML = `
      <style>
        p { border: 1px dashed #333 }
      </style>
      <p>Hello <slot></slot>!</p>
    `;
  }
}
```
```html
<!-- page.html -->
<hello-element>
  <b>Bitrock</b>
</hello-element>
```

### LitHTML
[LitHTML](https://github.com/Polymer/lit-html) is a small React-like library on top of Web standards which provides smart functionality to HTML templates, you can learn more with [this video](https://www.youtube.com/watch?v=Io6JjgckHbg&t=448s).

is not strictly related to Web Components but it can act as a template engine for them.

### lit-element
It's a [base class](https://github.com/Polymer/lit-element) that extends standard Web Components and adds LitHTML for the view and also some new custom lifecycle callbacks.

```bash
yarn add @polymer/lit-element
```
```javascript
import { LitElement, html } from '@polymer/lit-element';

class MyElement extends LitElement {
  // Shortcut to define observed attributes and a basic type-checking
  static get properties() {
    return {
      name: String
    }
  }
  
  // This methods MUST always return a LitHTML template, and will be invoked automatically
  // on mounting and each time and observed property will change, and it will receive 
  _render(props) {
    return html`
      <style>
        p { border: 1px dashed #333 }
      </style>
      <p>Hello ${props.name}!</p>
    `;
  }
}

customElements.define('my-element', MyElement);
```