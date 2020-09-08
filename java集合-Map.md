### 1.HashMap概述?
   + 比数组插入删除快，比链表寻址快
   + 是非同步的，线程不安全的，所以操作快
   + 头插法(1.7)，当出现哈希冲突时，先把新增节点插入到链表头部，然后再将整个链表移动一位。
   + 1.8是尾插法
### 2.HashMap什么时候扩容？
   + 默认的负载因子大小为0.75，也就是说，当一个map填满了75%的bucket时候，将会创建原来HashMap大小的两倍的bucket数组，来重新调整map的大小，并将原来的对象放入新的bucket数组中。这个过程叫作rehashing，因为它调用hash方法找到新的bucket位置。这个值只可能在两个地方，一个是原下标的位置，另一种是在下标为<原下标+原容量>的位置
### 3.HashMap多线程的时候出现循环链表(_**jdk1.8之前才有的问题，1.8采用尾插法**_)？
   + transfer方法
```
void transfer(Entry[] newTable, boolean rehash) {
    int newCapacity = newTable.length;
    for (Entry<K,V> e : table) {
        while(null != e) {
            Entry<K,V> next = e.next;
            if (rehash) {
                e.hash = null == e.key ? 0 : hash(e.key);
            }
            int i = indexFor(e.hash, newCapacity);
            e.next = newTable[i];
            newTable[i] = e;
            e = next;
        }
    }
}
```
   + https://www.bilibili.com/video/BV1mT4y177YC?from=search&seid=3794975601011959813
### 4.HashMap的put过程(jdk1.8)
   + 1.先计算key的hashCode
   + 2.检查是否初始化已经，没有的话需要先初始化
   + 3.如果没有hash冲突，直接放入桶中。有冲突直接插入到链表尾部。此时如果链表长度等于阈值8，且数组长度大于等于64，则转为红黑树，如果数组长度小于64优先扩容。
   + 4.如果key已经存在则覆盖
   + 5.如果桶满了（容量16 * 加载因子0.75），就需要 resize（扩容2倍后重排）
### 5.HashMpa红黑树转链表？
   + hashMap的红黑树不一定小于6的时候才会转换为链表，而是只有在resize的时候才会根据 UNTREEIFY_THRESHOLD 进行转换。

