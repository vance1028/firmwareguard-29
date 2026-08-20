# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

设备列表按 edge-v2 过滤后只返回一项，但 total 仍显示该租户的两台设备，客户端继续翻页得到空结果。先不要改代码，请记录 items、total 和类别输入，沿查询组装过程确定计数与结果集为何使用不同条件；调查中仓库实现、分页测试和配置维持不变。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-29
- 仓库地址：https://github.com/vance1028/firmwareguard-29.git
- parent SHA：1783d1ab35c2d63f0c066f58172ea7c6d6248066

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-29.git bug-repro
cd bug-repro
git checkout --detach 1783d1ab35c2d63f0c066f58172ea7c6d6248066
go test ./internal/service -run ^TestDeviceQueryTotalUsesClassFilter$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestDeviceQueryTotalUsesClassFilter$ -count=1
--- FAIL: TestDeviceQueryTotalUsesClassFilter (0.00s)
panic: runtime error: slice bounds out of range [:2] with capacity 1 [recovered, repanicked]

goroutine 8 [running]:
testing.tRunner.func1.2({0x65e760, 0x2eec94a20450})
	/usr/local/go/src/testing/testing.go:1974 +0x232
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1977 +0x349
panic({0x65e760?, 0x2eec94a20450?})
	/usr/local/go/src/runtime/panic.go:860 +0x13a
firmware-rollout-control/internal/rollout.(*Store).QueryDevices(0x2eec94a1a370, {{0x67810f, 0x8}, {0x0, 0x0}, {0x677ba6, 0x7}, 0xa, 0x0})
	/app/internal/rollout/store.go:189 +0x625
firmware-rollout-control/internal/service.(*FirmwareControl).Devices(...)
	/app/internal/service/firmware_control.go:131
firmware-rollout-control/internal/service_test.TestDeviceQueryTotalUsesClassFilter(0x2eec94bd8248)
	/app/internal/service/firmware_control_contract_test.go:402 +0x525
testing.tRunner(0x2eec94bd8248, 0x68c508)
	/usr/local/go/src/testing/testing.go:2036 +0xea
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:2101 +0x4c5
FAIL	firmware-rollout-control/internal/service	0.007s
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
$ go test ./internal/service -run ^TestDeviceQueryTotalUsesClassFilter$ -count=1
--- FAIL: TestDeviceQueryTotalUsesClassFilter (0.00s)
panic: runtime error: slice bounds out of range [:2] with capacity 1 [recovered, repanicked]

goroutine 21 [running]:
testing.tRunner.func1.2({0x233380, 0x2845cd44c000})
	/usr/local/go/src/testing/testing.go:1974 +0x1a0
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1977 +0x318
panic({0x233380?, 0x2845cd44c000?})
	/usr/local/go/src/runtime/panic.go:860 +0x12c
firmware-rollout-control/internal/rollout.(*Store).QueryDevices(0x2845cd3b8280, {{0x24cb6b, 0x8}, {0x0, 0x0}, {0x24c6b1, 0x7}, 0xa, 0x0})
	/app/internal/rollout/store.go:189 +0x488
firmware-rollout-control/internal/service.(*FirmwareControl).Devices(...)
	/app/internal/service/firmware_control.go:131
firmware-rollout-control/internal/service_test.TestDeviceQueryTotalUsesClassFilter(0x2845cd3fa248)
	/app/internal/service/firmware_control_contract_test.go:402 +0x324
testing.tRunner(0x2845cd3fa248, 0x260e70)
	/usr/local/go/src/testing/testing.go:2036 +0xc4
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:2101 +0x3a8
FAIL	firmware-rollout-control/internal/service	0.172s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

完成标准不是给出修复建议，而是结论必须说明触发条件、具体符号中的错误行为，以及它如何造成可观察异常。应从实际运行现象、相关源码路径和定向复现中定位具体 Go 文件和符号，说明错误动作如何一步步造成 TestDeviceQueryTotalUsesClassFilter 所揭示的异常；目标仓库代码、测试和配置零改动。
