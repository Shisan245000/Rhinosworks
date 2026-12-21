# Rhinosworks 本机 CAD 转换组件

桌面端在单独的 Node.js 进程内解析文件。SKP 使用 [OpenSKP 1.11.0](https://github.com/iamahsanmehmood/openskp)（MIT），STEP 和 STP 使用 [occt-import-js 0.0.23](https://github.com/kovacsv/occt-import-js/tree/c2148e54b456b571238d35cac037d304053d64b2) 及 [Open CASCADE Technology](https://github.com/Open-Cascade-SAS/OCCT/tree/d2abb6d844231cb8f29be6894440874a4700e4a5)。这些解析库均未嵌入生成的审阅 HTML。

组件著作权归各自权利人。随附许可适用于各自组件，包括组件许可允许的替换、修改及为调试这些修改而进行的逆向工程。Rhinosworks 的许可限制不缩减第三方许可授予的权利。

- 组件目录位于安装目录的 `publisher/node_modules`。OpenSKP、earcut、fflate、flatbuffers 和 three 的许可及版本见各自目录。
- occt-import-js 使用 LGPL 2.1。OCCT 使用 LGPL 2.1 及 OCCT 例外。安装包中的 `occt-import-js/dist` 原样保留发布版的 JS、WASM、`license.occt-import-js.txt` 和 `license.occt.txt`。另见 [OCCT 的例外条款](https://github.com/Open-Cascade-SAS/OCCT/wiki/license)。
- 上文链接为对应版本的源代码。构建时应使用包装库提交所记录的 occt 子模块版本。关闭桌面转换会话，备份并替换上述 dist 目录内的兼容文件，重启桌面程序后生效。启动和运行时均不锁定组件哈希。安装与修复会重新部署随附版本。
- 对外提供安装包前，应在同一下载渠道同步提供对应版本的完整源代码、编译脚本及许可说明，并复核第三方依赖和再分发要求。
