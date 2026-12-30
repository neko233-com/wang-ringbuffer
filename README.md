# wang-ringbuffer

English | [简体中文](README-CN.md)

Fixed-capacity overwrite ring buffer with FIFO pop/peek and zero-value empty results.

Capacity is normalized to at least one and must fit the Int32 index domain; oversized capacity asserts before allocating. Use `IsEmpty()` to distinguish empty from the stored zero value.
