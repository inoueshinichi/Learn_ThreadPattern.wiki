### 参考
+ https://learn.microsoft.com/ja-jp/cpp/mfc/reference/cmultilock-class?view=msvc-170

### MFCの同期処理
| 機能(クラス) | 内容 |
| :-- | :-- |
| CSemaphoreクラス | OSの排他領域であるセマフォを使った排他制御. |
| CMutex | アクセス制限1つバージョンのセマフォ. |
| CCriticalSection | 同一プロセス内のスレッド間の同期ならばミューテックスより実行処理が速い. |
| CEvent | 他のプロセスへの通知. 他の同期方法と異なりOSの排他領域を使用せずに直接スレッド同士で通知し合う. |
| CSingleLock | 一つのリソースへのアクセスを制御する. |
| CMultiLock | 複数のリソースへのアクセスを制御する. |

### CSemaphoreクラス
```
CSemaphore semaphore(
                Long セマフォの初期値カウント = 1,
                Long セマフォの最大使用カウント = 1,
                LPCTSTR セマフォの名前 = NULL,
                LPSECURITY_ATTRIBUTES セマフォのセキュリティ属性 = NULL);

SingleLock locker(&semaphore);
locker.Lock();

~~~

locker.Unlock();
```

### CMutexクラス
```
CMutex mutex(
             BOOL 生成時にロック状態にするか = FALSE,
             LPCTSTR ミューテックスの名前 = NULL,
             LPSECURITY_ATTRIBUTES ミューテックスのセキュリティ属性 = NULL);

SingleLock locker(&mutex);
locker.Lock();

~~~

locker.Unlock();
```

### CCriticalSectionクラス
```
CCriticalSection criticalSection; // 引数なし. CMutex x CSingleLockのような使い方
CSingleLock locker(&criticalSecction);
locker.Lock();

~~~

locker.Unlock();
```

### CEventクラス
```
CEvent event;
BOOL 処理結果 = event.SetEvent();

CSingleLock locker(&event);
locker.Lock();
```
イベントの発生を待つにはCSingleLockなどのアクセス制御クラスを利用するか, WaitForSingleObject[Ex], WaitForMultiObjects[Ex], WaitMsgForSingleObject, WaitMsgForMultiObjectsなどの待機関数を使用する.   

### CSingleLockクラス
```
CSingleLock locker(CSyncObject* 同期オブジェクトのポインタ,
                   BOOL 生成時にロックするか = FALSE);
BOOL 処理結果 = locker.Lock(DWORD タイムアウト時間 = INFINITE);

~~~

BOOL 処理結果 = locker.Unlock();
```

### CMultiLockクラス
```
CMultiLock locker(CSyncObject* ppObjects [],
                  DWORD dwCount,
                  BOOL bInitialLock = FALSE);

DWORD Lock(
    DWORD dwTimeOut = INFINITE,
    BOOL bWaitForAll = TRUE,
    DWORD dwWakeMask = 0);

BOOL Unlock();

BOOL Unlock(
    LONG lCount,
    LPLONG lPrevCount = NULL);
```

