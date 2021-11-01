# Fix it
- 编译整个包go build：      `<leader>b`
- go run：                `<leader>r`

会在quickfix窗口显示报错信息
- 跳转下一个错误：           `:cnext`
- 跳转上一个错误：           `:cprevious`
- 关闭quickfix窗口：        `:cclose`

# Test it
- 执行测试用例go test：     `<leader>t`
- 只测试当前光标所在的函数：  `:GoTestFunc`
- 编译测试用例不执行：       `:GoTestCompile`

- 颜色显示测试覆盖到的函数：  `:GoCoverage`
- 清除颜色：               `:GoCoverageClear`
- 一个开关执行以上两操作：    `:GoCoverageToggle`
- 打开一个html页面显示覆盖:  `:GoCoverageBrowser`

# Edit it
- `af`，`if`分别代表整个函数和函数内部，可以结合vim操作，例如： `vif` `dif` `yif` 同时函数外部注释会被当做函数的一部分被选中

### 结合Snippets插件
eerp对应
```
if err != nil {
    panic( )
          ^
          cursor position
}
```
其他打印函数
```
fn -> fmt.Println()
ff -> fmt.Printf()
ln -> log.Println()
lf -> log.Printf()
```
结构体中加入json标签会自动转换
在结构体字段后输入<blank>json<tab>
```
type foo struct {
    Message string .
                   ^ put your cursor here 
}
```
会得到
```
type foo struct {
	Message  string `json:"message"`
}
```
驼峰会被自动转为蛇形（也可设置为驼峰）
例如
```
type foo struct {
	Message    string `json:"message"`
	Ports      []int
	ServerName string `json:"server_name"`
}
```