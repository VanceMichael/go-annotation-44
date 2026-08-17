# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

实验室批次检测直接把进程打挂，一批样本送进去就崩。

```
$ ./bioctl lab run --samples 12
panic: sync: negative WaitGroup counter

goroutine 23 [running]:
...
$ echo $?
2
```

12 份样本里有 4 份是加急样本。按 README，加急样本走快速通道、普通样本走常规通道，但无论走哪条，每份样本都要产出且只产出一条结果，结果条数必须等于送检数。现在还没等出结果就崩了。

几个对照观察：

- `--samples 2` 能正常跑完，退出码 0、结果 2 条。样例里样本编号每第 3 个是加急，所以前 2 份都不是加急。
- `--samples 3` 就开始崩 —— 恰好是第一份加急样本进来的时候。
- 样本数越多越容易崩，但崩的时机和堆栈里的 goroutine 编号每次都不一样。
- `--workers 1`（把并发工位压到 1）同样会崩，所以看起来跟并发度本身没关系。

也就是说只要批次里含加急样本就会崩，不含加急样本就一切正常。

请先不要修改代码。先帮我定位根因，讲清楚为什么加急样本会导致这个 panic、为什么不含加急样本的批次不受影响、以及为什么把并发工位压到 1 也躲不过去，并给出实际执行过的复现命令与观察到的输出作为证据。结论确认后再讨论怎么改。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-44
- 仓库地址：https://github.com/VanceMichael/go-annotation-44.git
- parent SHA：523ea4fa0b5a46b5450cff4c709243f5760c4d6f

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-44.git bug-repro
cd bug-repro
git checkout --detach 523ea4fa0b5a46b5450cff4c709243f5760c4d6f
go test ./internal/lab/ ./internal/cli/ -run "TestRunBatchReturnsResultForEverySample|TestRunBatchWithPrioritySamples|TestRunBatchVerifyComplete|TestCLILabRunComplete" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/lab/ ./internal/cli/ -run "TestRunBatchReturnsResultForEverySample|TestRunBatchWithPrioritySamples|TestRunBatchVerifyComplete|TestCLILabRunComplete" -count=1
--- FAIL: TestRunBatchReturnsResultForEverySample (0.01s)
    lab_test.go:19: 结果条数应为 12, 实际 8
panic: sync: negative WaitGroup counter

goroutine 17 [running]:
sync.(*WaitGroup).Add(0x1a76677?, 0x645420?)
	/usr/local/go/src/sync/waitgroup.go:62 +0xd8
sync.(*WaitGroup).Done(...)
	/usr/local/go/src/sync/waitgroup.go:87
portbio/internal/lab.(*Lab).RunBatch.func1({{0xc0000122f0, 0x6}, {0xc0000122f6, 0x6}, 0x0, 0x2})
	/app/internal/lab/lab.go:96 +0x451
created by portbio/internal/lab.(*Lab).RunBatch in goroutine 6
	/app/internal/lab/lab.go:76 +0x1d3
FAIL	portbio/internal/lab	0.141s
panic: sync: negative WaitGroup counter

goroutine 18 [running]:
sync.(*WaitGroup).Add(0x1483da0?, 0x9a5d60?)
	/usr/local/go/src/sync/waitgroup.go:62 +0xd8
sync.(*WaitGroup).Done(...)
	/usr/local/go/src/sync/waitgroup.go:87
portbio/internal/lab.(*Lab).RunBatch.func1({{0xc000014890, 0x6}, {0xc000014896, 0x6}, 0x0, 0x2})
	/app/internal/lab/lab.go:96 +0x451
created by portbio/internal/lab.(*Lab).RunBatch in goroutine 6
	/app/internal/lab/lab.go:76 +0x1d3
panic: sync: negative WaitGroup counter
	panic: sync: negative WaitGroup counter

goroutine 9 [running]:
sync.(*WaitGroup).Add(0xc00020a380?, 0xc00020a380?)
	/usr/local/go/src/sync/waitgroup.go:62 +0xd8
sync.(*WaitGroup).Done(...)
	/usr/local/go/src/sync/waitgroup.go:87
panic({0x6d0d40?, 0x7bbfc0?})
	/usr/local/go/src/runtime/panic.go:770 +0x132
sync.(*WaitGroup).Add(0xc000014810?, 0x6?)
	/usr/local/go/src/sync/waitgroup.go:62 +0xd8
sync.(*WaitGroup).Done(...)
	/usr/local/go/src/sync/waitgroup.go:87
portbio/internal/lab.(*Lab).RunBatch.func1({{0xc000014810, 0x6}, {0xc000014816, 0x6}, 0x1, 0x2})
	/app/internal/lab/lab.go:88 +0x285
created by portbio/internal/lab.(*Lab).RunBatch in goroutine 6
	/app/internal/lab/lab.go:76 +0x1d3
panic: sync: negative WaitGroup counter

goroutine 11 [running]:
sync.(*WaitGroup).Add(0x1477956?, 0x9a5d60?)
	/usr/local/go/src/sync/waitgroup.go:62 +0xd8
sync.(*WaitGroup).Done(...)
	/usr/local/go/src/sync/waitgroup.go:87
portbio/internal/lab.(*Lab).RunBatch.func1({{0xc000014830, 0x6}, {0xc000014836, 0x6}, 0x0, 0x2})
	/app/internal/lab/lab.go:96 +0x451
created by portbio/internal/lab.(*Lab).RunBatch in goroutine 6
	/app/internal/lab/lab.go:76 +0x1d3
FAIL	portbio/internal/cli	0.108s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/lab/ ./internal/cli/ -run "TestRunBatchReturnsResultForEverySample|TestRunBatchWithPrioritySamples|TestRunBatchVerifyComplete|TestCLILabRunComplete" -count=1
--- FAIL: TestRunBatchReturnsResultForEverySample (0.02s)
    lab_test.go:19: 结果条数应为 12, 实际 9
panic: sync: negative WaitGroup counter

goroutine 26 [running]:
sync.(*WaitGroup).Add(0x15f43ab?, 0x25d520?)
	/usr/local/go/src/sync/waitgroup.go:62 +0x108
sync.(*WaitGroup).Done(...)
	/usr/local/go/src/sync/waitgroup.go:87
portbio/internal/lab.(*Lab).RunBatch.func1({{0x40000aa240, 0x6}, {0x40000aa246, 0x6}, 0x0, 0x2})
	/app/internal/lab/lab.go:96 +0x470
created by portbio/internal/lab.(*Lab).RunBatch in goroutine 18
	/app/internal/lab/lab.go:76 +0x178
FAIL	portbio/internal/lab	0.043s
panic: sync: negative WaitGroup counter

goroutine 14 [running]:
sync.(*WaitGroup).Add(0x8957ac?, 0x582dc0?)
	/usr/local/go/src/sync/waitgroup.go:62 +0x108
sync.(*WaitGroup).Done(...)
	/usr/local/go/src/sync/waitgroup.go:87
portbio/internal/lab.(*Lab).RunBatch.func1({{0x4000010860, 0x6}, {0x4000010866, 0x6}, 0x0, 0x2})
	/app/internal/lab/lab.go:96 +0x470
created by portbio/internal/lab.(*Lab).RunBatch in goroutine 6
	/app/internal/lab/lab.go:76 +0x178
FAIL	portbio/internal/cli	0.020s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

目标仓库零改动（git status 干净，无新增、修改或删除文件）。
准确指出出问题的 Go 文件与具体符号。
说明加急样本这条分支上等待计数被多释放了一次，并解释这一点如何使计数降到负值从而触发 sync: negative WaitGroup counter 的 panic，导致整批检测无法产出结果。
解释为什么不含加急样本的批次完全正常、为什么把并发工位数压到 1 仍然会崩（问题出在释放次数而不是并发度），以及为什么崩溃时机与堆栈中的 goroutine 编号每次不同。
给出实际执行过的复现命令与观察到的输出作为证据，而非仅凭阅读代码推断。
