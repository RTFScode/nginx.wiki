## `nginx`数组结构设计
`nginx`数组结构的设计依赖于`nginx`内存池的设计
```
*	nginx数组的使用是依赖ngx内存池的
*	并且nginx数组是设计用来存储小数据的
*/
typedef struct {
    void        *elts;		//数组的内存地址，首元素指针
    ngx_uint_t   nelts;		//未使用元素的索引
    size_t       size;		//每个元素的大小
    ngx_uint_t   nalloc;	//分配元素个数
    ngx_pool_t  *pool;		//内存池，就是整个内存池的首节点
} ngx_array_t;
```
- `nginx`提供了四个外部调用的接口
  - `ngx_array_create(ngx_pool_t *p, ngx_uint_t n, size_t size)`
    - 从内存池中申请内存创建一个`nginx`数组管理结构，每个元素大小为`size`,一共`n`个元素。
  - `ngx_array_destroy(ngx_array_t *a)`
    - 销毁数组，需要注意的是销毁工作分两步，1.销毁数组元素的内存;2.销毁数组管理结构的内存。
  - `ngx_array_push(ngx_array_t *a)`
    - 增加一个元素，如果原来分派这个内存的pool的d->last和数组的结束地址重合并且pool中有足够的内存在分配一个元素，则在这个pool上直接分配，否则重新申请一个2倍大小的数组；原来的数组内存并不释放。
  - `ngx_array_push_n(ngx_array_t *a,ngx_uint_t n)`
    - 增加n个数组元素，实现与`ngx_array_push()`相同；
## `nginx`数组内存使用总结
- `ngxin`数组内存使用是继承了`ngxin`内存池的思想，要么不释放，要么全释放(pool),所以对于这个特征，`nginx`的数组使用与小内存的数组使用，如果数组元素占用的内存较大，那么在扩容的时候就会把之前的内存搁置，不释放也不能被使用。
- 对于`nginx`数组扩容方面，每次扩容到原来数组大小的两倍，这样的设计可以<font color=red>更加容易的命中</font>数组直接扩容的条件
```
		/*
		*	数组结束位置是d.last         就是pool的可用位置
		*	并且pool剩余内存足够分配一个size的数组元素
		*/
        if ((u_char *) a->elts + size == p->d.last
            && p->d.last + a->size <= p->d.end)
```
这种思想在程序设计上可以应用，使用这种贪心分配（自己发明的说法，就是多分配）让程序更容易命中高性能的程序代码。