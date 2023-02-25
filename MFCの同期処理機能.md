### 参考
+

### MFCの同期処理
| 機能(クラス) | 内容 |
| :-- | :-- |
| CSemaphoreクラス | セマフォ |
| CMutex | ミューテックス |
| CCriticalSection | クリティカルセクション |
| CEvent | イベント |
| CSingleLock | 一つのリソースへのアクセスを制御する |
| CMultiLock | 複数のリソースへのアクセスを制御する |

### CSemaphoreクラス
```
CSemaphore インスタンス名(
                Long セマフォの初期値カウント = 1,
                Long セマフォの最大使用カウント = 1,
                LPCTSTR セマフォの名前 = NULL,
                LPSECURITY_ATTRIBUTES セマフォのセキュリティ属性 = NULL);
```