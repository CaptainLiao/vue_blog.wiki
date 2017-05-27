### 数据倒序
````
ArticleSchema.statics = {
    fetch(cb) {
        return this.find({})
                .sort({'_id':-1})
                .exec(cb);
    }
}
````