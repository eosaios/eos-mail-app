# Mail Dev / Beta 候选构建

`.github/workflows/mail-candidate.yml` 从指定的 `eosaios/eos-mail` 单仓提交生成测试渠道安装包。`build.yml` 仅编译 macOS 图标。候选构建只生成 Actions artifacts，不创建公开 Release，不上传平台，不提升 stable。

`base_ref`（包括 MSIX 复验） 必须填写完整 40 位提交 SHA。Mac 产出 Apple Silicon 的 Dev 与 Beta DMG；Windows 产出 x64 Beta NSIS；Linux 产出 x64 Beta DEB。两个渠道均显式连接生产账号服务，应用标识、回跳协议、钥匙串与本地数据相互独立。

需要两个只读源码 deploy keys：`EOS_MAIL_DEPLOY_KEY`、`MAIL_CORE_BUILD_KEY`。私有内核固定在 `dcde59795af5cfcf422e3d16e9f147b498830413`；Windows checkout 保留 LF 提示文件，并静态链接 CRT。内核启动握手必须确认既定 Mail pack / contract；不以新摘要替代契约检查。

```sh
gh workflow run mail-candidate.yml --repo eosaios/eos-mail-app \
  -f base_ref=FULL_MAIL_COMMIT_SHA \
  -f beta_version=0.2.0-beta.2 \
  -f dev_version=0.2.0-dev.2 \
  -f platforms=all \
  -f run_tests=true \
  -f run_base_tests=true
```

默认先在独立目录运行 Rust 默认特性测试、完整候选版前端/Rust 测试，然后构建安装包。只有相同业务源码的原生测试已通过，且仅重跑打包时，才关闭对应测试输入，并在发布记录中引用先前运行。`ai_library_tests_only=true` 用于仅修复 AI 库测试夹具的复验：业务源码必须未改，上一原生全套运行的其他目标须已通过，并保留两次运行记录。所有渠道从固定提交构建内核，不复用旧内核制品。调用方请移除第二个源码参数和旧内核复用参数。

每个安装包在真实安装目录中运行 `--build-info` 和 `--verify-package`，再输出 `*.manifest.json`，记录渠道、环境、版本、文件大小/SHA256 和私有内核清单。Mac 另外检查代码签名。Beta 与 Dev artifacts 分别上传，避免后一渠道构建失败影响前一渠道制品的保存。

Linux 本轮分发使用 DEB。AppImage 工具会改写嵌套 ELF，当前不纳入固定摘要内核的候选分发。Mac 为 ad-hoc 签名，Windows 未做代码签名；真实账号登录、收发、AI 场景和正式签名/公证仍需在公开正式发布前验收。

## 只编译验证

选择 `compile_only=true`、`platforms=all` 并指定完整的 Mail 提交 SHA。此模式检查固定内核握手、前端构建和原生 release 编译，跳过测试、打包及制品上传。不要传 Stable 版本或 MSIX 参数。构建通过不代表已验证安装和运行。
