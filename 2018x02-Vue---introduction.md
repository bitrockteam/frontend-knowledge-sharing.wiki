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
  <div>{{comment.timestamp | formatDate}}</div>
  <p>
    {{ title }} - {{ comment.message }}
  </p>
  </article>
</template>

<script>
  export default {
    name: 'MyComponent',
    props: {
      comment: Object
    },
    components: {MyImportedComponent},
    methods: {
      getUserName () {
        return firebase.auth.currentUser.displayName
      },
    },
    data: () => ( {
      title: 'Hello Vue!'
    },
  }
</script>

```
In a component you can add a "data", it's like a local store.
And with the {{}} we bind the message saved in the local store to template.

You can find the complete guide on: https://vuejs.org/v2/guide/

