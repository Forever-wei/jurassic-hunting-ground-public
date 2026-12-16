# SHA-256 文件校验清单

**当前没有已验证的 SHA-256 值。** 文件大小不能推算哈希值；必须对实际文件字节计算。

| 文件 | 报告大小 | SHA-256 | 状态 |
| --- | ---: | --- | --- |
| `JurassicConsole-V3.zip` | 3,249,481 B | 待计算 | 等待原始文件 |
| V3-A 实机截图 | 待补 | 待计算 | 等待上传 |
| V3-B 实机截图 | 待补 | 待计算 | 等待上传 |
| “148 自改”12 张 BLP 包 | 待补 | 待计算 | 等待上传及发布审核 |

Windows PowerShell：`Get-FileHash -Algorithm SHA256 .\JurassicConsole-V3.zip`

Linux/macOS：`sha256sum JurassicConsole-V3.zip`

请对最终实际上传的文件重新计算；重新打包会改变 ZIP 哈希。
