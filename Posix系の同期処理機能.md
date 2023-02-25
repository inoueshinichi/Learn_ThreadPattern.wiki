### 参考
+ https://github.com/inoueshinichi/Book_PthreadOnLinux

### Posixのpthread系の同期処理
| 機能 | 内容 |
| :-- | :-- |
| pthread_mutex_* | Mutexが中心. C言語時代に作られたものなので, Cポインタを利用する. pthread_mutex_* と*に続く名前で関数化されている. |