### HashMap
#### 1.HashMap概述?
   + 比数组插入删除快，比链表寻址快
   + 是非同步的，线程不安全的，所以操作快
   + 头插法(1.7)，当出现哈希冲突时，先把新增节点插入到链表头部，然后再将整个链表移动一位。
   + 1.8是尾插法
   + 是无序的，遍历出的顺序和插入顺序不一致
   + 存储的是封装好的Entry对象
   + key是null的时候存储数组的第0个位置
#### 2.HashMap什么时候扩容？
   + 默认的负载因子大小为0.75，也就是说，当一个map填满了75%的bucket时候，将会创建原来HashMap大小的两倍的bucket数组，来重新调整map的大小，并将原来的对象放入新的bucket数组中。这个过程叫作rehashing，因为它调用hash方法找到新的bucket位置。这个值只可能在两个地方，一个是原下标的位置，另一种是在下标为<原下标+原容量>的位置
#### 3.HashMap多线程的时候出现循环链表(_**jdk1.8之前才有的问题，1.8采用尾插法**_)？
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
#### 4.HashMap的put过程(jdk1.8)
   + 1.先计算key的hashCode
   + 2.检查是否初始化已经，没有的话需要先初始化
   + 3.如果没有hash冲突，直接放入桶中。有冲突直接插入到链表尾部。此时如果链表长度等于阈值8，且数组长度大于等于64，则转为红黑树，如果数组长度小于64优先扩容。
   + 4.如果key已经存在则覆盖
   + 5.如果桶满了（容量16 * 加载因子0.75），就需要 resize（扩容2倍后重排）
#### 5.HashMpa红黑树转链表？
   + hashMap的红黑树不一定小于6的时候才会转换为链表，而是只有在resize的时候才会根据 UNTREEIFY_THRESHOLD 进行转换。
#### 6.关于hash计算？
   + 扰动函数，1.8扰动函数hash，先将key的hashCode右移16位，然后再用hashCode与右移16位后的值做异或操作
   + 为什么要将key.hashCode()右移16位？为了将hashCode的高位与低位混合，来增大hashCode的随机性减少碰撞，同时也保留了hashCode的高位的特征。
   + 如果不使用扰动函数，且键值本身分布的就不够均匀，如果遇到了等差数列低位比较规律，那碰撞就会相当严重。
   + 为什么要再对hash结果使用与运算？因为int型的范围太大了，无法构造这么大的一个数组在内存中，所以要进行与运算取模。
   + jdk1.7 扰动算法,通过一系列右移和异或操作
```
h^=k.hashCode();
h^=(h >>> 20) ^ (h >>> 12);
h^(h>>>7) ^ (h >>> 4);
```
#### 7.如何尽量减少hash碰撞？
   + 根据业务情况事先计算好可能存储的数据量，创建合适的容量。
   + 修改扰动函数算法 ，使其更均匀。
   + 修改hash算法。如：开放定址法、再哈希、建立一个公共溢出区。
   +使用自增长的业务字段做为key。
#### 8.jdk1.8为什么不使用二叉树，而是红黑树，为什么不一开始就使用红黑树？
   + 二叉树存在查找缺陷，特殊场景下会变成线性，这样又回到了链表的结构。而红黑树在数据变动时可以通过左旋、右旋来保持树的平衡，这样就解决了链表深度的问题
   + 保持平衡是需要付出代价的，但是这样的代价比遍历线性表要少，所以当长度超过8时使用红黑树，如果链表长度短根本不需要引入红黑，这样反而会降低查询效率
#### 9.哈希种子(hasSeed)是什么？
   + 为了让哈希值更散列，通过环境变量`jdk.map.althashing.threshold`来配置
#### 10.modCount干什么用？
   + 为了防止并发操作，在遍历的过程中删除时提供的一种快速失败机制。
   + remove的时候modCount加1，而迭代器的expectedModCount并没有变化，所以下一次操作的时候就报异常了
   + 可以使用迭代器的remove方法来避免，因为这里同时修改了modCount和expectedModCount

***

### HashTable
 #### 1.HashTable与HashMap的不同？
   + 默认容量不同，扩容方式不同，tablel默认11，扩容是2倍+1，而map是直接2倍
   + HashTable线程安全，HashMap非线程安全
   + 查询性能不同，HashTable因为加锁了，所以慢
   + HashTable的key和value不能是null值，这是jdk规范导致的
   + hash值算法不同，HashTable用hashCode直接取模，而HashMap是进行了扰动算法后进行与运算。
 ### 2.ConcurrentHashMap和Hashtable的区别
   + Hashtable是整体加一把锁，所以当数据量达到一定程序的时候，锁定时间长，性能就会很差。ConcurrentHashMap引入分隔机制，不论变的多大只锁定一部分，其它线程不必等待迭代完了才能访问

***

### ConcurrentHashMap(jdk1.7)
#### 1.概述
   + ConcurrentHashMap的数据结构是由一个Segment数组和多个HashEntry组成
   + 并发级别指的是segments的个数，segments最多只能有2的16次方个
   + 采用局部扩容，当超过segments的容量*加载因子时就对当前segments进行扩容，2倍
   + key不能为null
#### 2.初始化过程
   + 先计算segments的容量，生成segments数组，都是2的幂次方，默认16
   + 再计算每个segments的容量，也都是2的幂次方，最小容量2
   + 再生成第0个segments的元素，用来做为元数据，便于后面put时使用
#### 3.CAS
   + 采用乐观锁的方式，由操作系统在内存中完成元子操作
   + 存在 ABA 问题（ABA 问题是指在 CAS 两次检查操作期间，目标变量的值由 A 变为 B，又变回 A，但是 CAS 看不到这中间的变换，对它来说目标变量的值并没有发生变化，一直是 A，所以 CAS 操作会继续更新目标变量的值。）
   + unsafe操作`UNSAFE.compareAndSwapInt(person,I_OFFSET,person.i,person.i+1)`，person:操作对象，I_OFFSET：属性的偏移量（），当前值：person.i，预期值：person.i+1
   + 取数组中第2个元素
```
//数组中存放的对象的对象头大小
int ns=UNSAFE.arrayIndexScale(String[].class);
//数组中第一个元素的起始位置
int base=UNSAFE.arrayBaseoffset(String[].class);
System.out.println(UNSAFE.getObject(person.table,base+2*ns));
```
#### 4.put操作过程
   + 用key的hashCode先计算segment的下标，用hashCode高位与segmentMash(segments.length-1)做与位运算
   + 再用key的hashCode计算在segment当中数组的下标，用hashCode低位与hashEntry[].length-1做与位运算
   + 利用继承过来的ReentrantLock尝试获取锁，获取到直接CAS插入到指定位置，如果有其它线程已经获取到锁，就通过自旋(自旋就是一个循环获取锁的过程)的方式继续调用tryLock()方法去获取锁，超过指定次数就挂起，等待唤醒
   + CAS插入方式，通过UNSAFE操作复制s0的属性，生成segment，再通过UNSAFE操作插入segment，过程中有多次check防止并发
   + 自旋次数,如果cpu核心>1那么就是64次，否则一次
#### 5.get操作过程
   + ConcurrentHashMap的get操作跟HashMap类似，只是ConcurrentHashMap第一次需要经过一次hash定位到Segment的位置，然后再hash定位到指定的HashEntry，遍历该HashEntry下的链表进行对比，成功就返回，不成功就返回null
#### 6.size()操作
   + 因为他是并发操作的，就是在你计算size的时候，他还在并发的插入数据，可能会导致你计算出来的size和你实际的size有相差（在你return size的时候，插入了多个数据），要解决这个问题，JDK1.7版本用两种方案
   + 第一种方案他会使用不加锁的模式去尝试多次计算ConcurrentHashMap的size，最多三次，比较前后两次计算的结果，结果一致就认为当前没有元素加入，计算的结果是准确的
   + 第二种方案是如果第一种方案不符合，他就会给每个Segment加上锁，然后计算ConcurrentHashMap的size返回

***

### ConcurrentHashMap(jdk1.8)
#### 1.概述
+ JDK1.8的实现已经摒弃了Segment的概念，而是直接用Node数组+链表+红黑树的数据结构来实现，并发控制使用Synchronized和CAS来操作，整个看起来就像是优化过且线程安全的HashMap，虽然在JDK1.8中还能看到Segment的数据结构，但是已经简化了属性，只是为了兼容旧版本
+ 在初始化的时候是一个空实现，具体的初始化是在put操作中实现的，属于懒汉模式
+ 
![ConcurrentHashMap数据结构](https://upload-images.jianshu.io/upload_images/5220087-63281d7b737f1109.png)
#### 2.put操作
+ 如果没有初始化就先调用initTable（）方法来进行初始化过程
+ 如果没有hash冲突就直接CAS插入
+ 如果还在进行扩容操作就先进行扩容
+ 如果存在hash冲突，就加锁来保证线程安全，这里有两种情况，一种是链表形式就直接遍历到尾端插入，一种是红黑树就按照红黑树结构插入
+ 最后一个如果Hash冲突时会形成Node链表，在链表长度超过8，Node数组超过64时会将链表结构转换为红黑树的结构，break再一次进入循环
+ 如果添加成功就调用addCount（）方法统计size，并且检查是否需要扩容
#### 3.get操作
+ 计算hash值，定位到该table索引位置，如果是首节点符合就返回
+ 如果遇到扩容的时候，会调用标志正在扩容节点ForwardingNode的find方法，查找该节点，匹配就返回
+ 以上都不符合的话，就往下遍历节点，匹配就返回，否则最后就返回null
#### 4.size操作
+ 在JDK1.8版本中，对于size的计算，在扩容和addCount()方法就已经有处理了，JDK1.7是在调用size()方法才去计算，其实在并发集合中去计算size是没有多大的意义的，因为size是实时在变的，只能计算某一刻的大小，但是某一刻太快了，人的感知是一个时间段，所以并不是很精确
***
### ConcurrentHashMap 1.7和1.8的区别
+ JDK1.8的实现降低锁的粒度，JDK1.7版本锁的粒度是基于Segment的，包含多个HashEntry，而JDK1.8锁的粒度就是HashEntry（首节点）
+ JDK1.7版本的实现ReentrantLock+Segment+HashEntry，JDK1.8版本的实现synchronized+CAS+HashEntry+红黑树
+  
***
### 参考：
+ https://www.jianshu.com/p/865c813f2726
+ https://www.bilibili.com/video/BV1x741117jq?p=3
+ https://www.jianshu.com/p/ace20ab375bd
+ https://www.imooc.com/article/297382