# DistributedLock

使用 jgroups 實現，詳細說明參考 http://www.jgroups.org/manual/html/user-building-blocks.html#LockService

使用 java 執行 DistributedLock 時，需額外加參數 才能正常 bind ip

`java -Djgroups.bind_addr="127.0.0.1" sample.java.DistributedLock`