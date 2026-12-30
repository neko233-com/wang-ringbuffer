# wang-ringbuffer

[English](README.md) | 简体中文

固定容量覆盖式环形缓冲区，支持 FIFO pop/peek，空时返回零值。

容量至少为 1，必须符合 Int32 下标范围；超限在分配前断言失败。使用 `IsEmpty()` 区分空缓冲区和存储的零值。
