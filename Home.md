# VUE 使用

### 路由跳转
````
methods: {
      jumpDetail: function(id) {
        this.$router.push('/blog?id=' + id);
      }
    }
````

### 动态绑定属性或id
````
 <a class="b-title"  v-bind:id="oitem._id" @click="jumpDetail(oitem._id)" title="点击查看文章"></a>
````
