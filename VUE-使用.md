
### 路由跳转并回到顶部
````
methods: {
      jumpDetail: function(id) {
        this.$router.push('/blog?id=' + id);
      }
    }
````
route.js
````
const scrollBehavior = (to, from, savedPosition) => {
  if (savedPosition) {
    return savedPosition
  } else {
    return { x: 0, y: 0 }
  }
};

export default new Router({
  mode: 'history',
  base: __dirname,
  scrollBehavior,
  routes: [index, blog, project, about, list]
})
````

### 动态绑定属性或id
````
 <a class="b-title"  v-bind:id="oitem._id" @click="jumpDetail(oitem._id)"></a>
````
