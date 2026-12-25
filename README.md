# golangci-config

所有 Go 仓库共用的 golangci-lint 配置（golangci-lint v2.15+，Go 1.27+）。

- 公开版：`github.com/solarhell/golangci-config`
- 私有副本：`github.com/wolotech/golangci-config`，内容与公开版保持一致

## 使用

把 [`.golangci.yml`](.golangci.yml) 原样复制到仓库根目录（与 `go.mod` 同级）：

```sh
curl -fsSL https://raw.githubusercontent.com/solarhell/golangci-config/main/.golangci.yml -o .golangci.yml
golangci-lint fmt ./...   # gofmt + import 分组
golangci-lint run ./...
```

GitHub Actions：

```yaml
- uses: golangci/golangci-lint-action@v9
  with:
    version: v2.15
```

使用方仓库**不要修改**这份文件。确有业务专属规则（例如 wolowork-backend 的错误契约、
importas 白名单）的仓库，在本地补充文件里追加，由仓库脚本合成 `.golangci.yml`，
并在 CI 校验公共部分与本仓库一致。

## 规则要点

底稿是 [maratori/golangci-lint-config](https://github.com/maratori/golangci-lint-config)（见 [NOTICE](NOTICE)），在其上：

**只用新标准库（depguard，全部代码）**

| 禁止 | 改用 |
|---|---|
| `encoding/json`（v1）、sonic、jsoniter、goccy/go-json、segmentio json | `encoding/json/v2`、`encoding/json/jsontext` |
| google/uuid、gofrs/uuid、satori/go.uuid | Go 1.27 标准库 `uuid` |
| `math/rand` | `math/rand/v2` |
| `io/ioutil` | `io`、`os` |
| `golang.org/x/exp/{slices,maps,slog,constraints}` | 标准库 `slices`、`maps`、`log/slog`、`cmp` |
| `github.com/pkg/errors`、`golang.org/x/xerrors` | `errors`、`fmt.Errorf("%w")` |
| `github.com/golang/protobuf` | `google.golang.org/protobuf` |
| `log`（main.go 除外） | `log/slog` |

depguard 按前缀匹配，`encoding/json$` 必须带 `$`，否则会连 v2 和 jsontext 一起禁掉。

**测试**

- 禁 mock 库（testify/mock、gomock、mockery、sqlmock、pgxmock、redismock、httpmock、gock），用真实依赖或会校验请求的 fake。
- 测试里禁 `time.Sleep`，用 `synctest.Test` + `synctest.Sleep`；禁 `httptest.NewServer/NewTLSServer/NewUnstartedServer`，用 Go 1.27 的 `httptest.NewTestServer`。
- `testpackage`：测试放在 `xxx_test` 包，只经导出 API 验证。
- `paralleltest` + `tparallel`：测试默认并行；不能并行的写 `//nolint:paralleltest // 原因`。
- `usetesting` 全开：`t.Context()`、`t.TempDir()`、`t.Setenv()`、`t.Chdir()`。

**结构与正确性**

- `exhaustive`：switch 与 map 字面量必须穷尽枚举，且必须写 `default`。
- `exhaustruct_v5`：结构体字面量写全字段（只豁免少数第三方配置类型）。
- `govet` 全部分析器，`shadow` 用 strict。
- `gosec` 全开（含 G115 整数转换溢出）。
- `nolintlint`：`//nolint` 必须指明 linter 并写原因。
- 全局禁 `print`/`println`/`fmt.Print*`（`cmd/`、`tools/` 除外）。
- `encoding/json/v2` 与 `encoding/json/jsontext` 严格契约：通过 `forbidigo` 全局禁止 5 个宽松解析选项（`MatchCaseInsensitiveNames`、`StringifyNumbers`、`OmitZeroStructFields`、`AllowDuplicateNames`、`AllowInvalidUTF8`）与 4 个 v1 序列化兼容选项（`FormatNilMapAsNull`、`FormatNilSliceAsNull`、`EscapeForHTML`、`EscapeForJS`）。

**与 maratori 的差异**

- 去掉 `mnd`（魔法数字）、`godot`（注释英文句号，与中文注释冲突）、`golines`（自动折行）。
- 加 `contextcheck`、`exhaustruct_v5`、`exhaustive` 要求 `default`。
- `warn-unused: false`：共用配置里部分豁免规则在某些仓库天然用不上。

**格式化**

`gofmt`（`interface{}` 改写为 `any`）+ `gci` import 分组：

```
标准库
第三方
自家组织：github.com/{solarhell,wolotech,wolodata,wcproto,loomagent}、buf.build/gen/go
本模块（从 go.mod 读取）
```

## 修改流程

1. 在本仓库改 `.golangci.yml`，CI 跑 `golangci-lint config verify`。
2. 同步到 `wolotech/golangci-config`。
3. 各使用方仓库更新副本，并修掉新规则报出的问题。
