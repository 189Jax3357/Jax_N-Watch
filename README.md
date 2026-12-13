# Jax_N-Watch
这份东西是我在读 `02_nwatch_game_freertos` 时的笔记整理。它不是"FreeRTOS 入门教程"，市面上那种教程网上到处都是；我想做的是把这个具体工程里**每一处和 RTOS 有关的设计**摊开讲清楚，包括作者为什么这么写、这么写有什么隐患、换我会怎么改。看完你应该能做到：打开任意一个 CubeMX 生成的 FreeRTOS 工程，知道从复位到第一个任务跑起来的这几十行代码背后发生了什么。  先把工程的基本盘摆出来，后面所有讨论都建立在这些事实上

1. **`xTaskCreate` 的栈参数是"字"，`osThreadAttr_t.stack_size` 是"字节"。** 差 4 倍，别混。
2. **任务函数里 `return` 会进 `prvTaskExitError` 死循环。** 想结束任务就用 `vTaskDelete(NULL)`，函数体写成 `while(1)`。
3. **在 `osKernelStart()` 之前不能有任何阻塞调用**，包括 `osDelay`、`xQueueReceive`。
4. **同优先级任务靠时间片轮转，前提是 `configUSE_TIME_SLICING` 为 1（默认）。** 但别指望它做同步——时间片不是锁。
5. **`while(标志)` 在 RTOS 里几乎总是错的**，除非你能证明等待者优先级不高于持有者。正经工具是 Mutex。
6. **中断里只用 `...FromISR` 版本，并且中断优先级数值 ≥ `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`。**
7. **`pvPortMalloc` 会返回 NULL**，`memset` 之前先判空，否则往 0 地址写就是 HardFault。
8. **`vTaskDelete(NULL)` 之后不要再碰栈上变量**，也别指望后面的 `return` 有意义。
9. **想看谁在跑**：`vTaskList(buf)` 需要 512 字节以上的缓冲，打印出来能一眼看出哪个任务栈快见底。
10. **节拍用 `vTaskDelayUntil`，别用 `vTaskDelay` 拼周期**，除非你不关心累积漂移。
