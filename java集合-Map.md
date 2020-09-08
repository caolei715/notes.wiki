### 1.HashMap概述?
   + 比数组插入删除快，比链表寻址快
   + 是非同步的，所以操作快
   + 头插法，当出现哈希冲突时，先把新增节点插入到链表头部，然后再将整个链表移动一位。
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
### 4.HashMap是

