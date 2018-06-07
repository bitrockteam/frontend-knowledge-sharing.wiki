Install the official CLI

```bash
yarn global add @vue/cli
```
All vue-cli template options on this link: https://github.com/vuejs-templates

To start a new pwa vue project 

```bash
vue init pwa my-project
cd my-project
npm install
npm run dev
```

vue-cli create the webpack config for run and build the app.
Now you have an hot reload server on localhost:8080
Then find the srv folder and start coding your Vue.js app!

## VUE ESSENTIALS
### .vue file
Vue is a progressive framework for building user interfaces. 
Let start with a .vue files

```javascript
<template>
</template>

<script>
  export default {
    name: 'MyComponent',
  }
</script>

<style lang="scss" rel="stylesheet/scss" scoped>
</style>
```

As you can see we have three main block: <template>, <script>, <style>
* <template>: Contains all the "html" and it must have only one first level child.
* <script>: Contains all the "js" and the most important things, the declaration of your component 
* <style>: You can use plain css or scss (like the example) and declare if the style is scoped (only for this component) or not

### Component

```javascript
<template>
  <article>
  <div>{{comment.timestamp}}</div>
  <p>
    {{ title }} - {{ comment.message }}
  </p>
  <MyImportedComponent />
  </article>
</template>

<script>
  import MyImportedComponent from '@/components/MyImportedComponent'
  export default {
    name: 'MyComponent',
    props: {
      comment: Object
    },
    components: {MyImportedComponent},
    methods: {
      getUserName () {
        ...your function
      },
    },
    computed: {
      sum () {
        ...your function
      },
    },
    data: () => ( {
      title: 'Hello Vue!'
    },
  }
</script>

```

* name: Name of your component
* data: like a local store, you can save your temp data and with the {{}} you bind the message to template.
* props: the properties inherited from a parent component
* components: To use other components you need in the template you need to import the file and add in this object
* methods: define here all the methods that you need... already bind in the component instance
* computed: to avoid too many template expressions with too logic you can define a computed property

### Basic Directive and
 
```javascript
<template>
  <article>
  <h1 v-if="ok">Yes</h1>
  <h1 v-else>No</h1>
  <li v-for="item in items">
    {{ item.message }}
  </li>
  <a @click="doSomething"></a>
  <a :href="url"></a>
  </article>
</template>
```

* v-if: conditional rending
* v-else: can add an else block to a conditional rendering.
* v-for: can use the v-for directive to render a list of items based on an Array.
* @ (v-on): listen a DOM event and trigger the function
* : (v-bind): to bind a value to an HTML attribute



You can find the complete guide on: https://vuejs.org/v2/guide/

API: https://vuejs.org/v2/api/

Component Lifecycle: https://vuejs.org/v2/guide/instance.html#Lifecycle-Diagram

