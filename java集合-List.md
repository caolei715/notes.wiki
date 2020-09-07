### 1. ArrayList和LinkedList区别？
   + 实现的数据结构不一样，ArrayList基于动态数组，LinkedList基于链表
   + 对于随机访问，ArrayList速度要优于LinkedList,因为ArrayList基于下标可以随机定位，而LinkedList要一步步移动指针。
   + 当插入的数据量小时二者速率相差不大，大量插入时如果是在列表容量的前1/10，LinkedList要优于ArrayList，越往后性能越差，一般首选用ArrayList。因为LinkedList可以实现队列、栈、双端链表等数据结构，所以有特殊需要的时候可以使用，或者在大数据量更新，且是在列表前端部分时可以使用LinkedList,反之使用ArrayList
### 2. xxxxxxxxxxxxxx？