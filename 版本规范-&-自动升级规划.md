## 🛠 版本控制

- Major: 主版本号的程序集不可互换。这些重写使得无法实现向后兼容性。
- Minor: 主版本号相同，而次版本号不同，照顾到了向后兼容性。
- Build: 内部版本号的不同表示对相同源所作的重新编译。这适合于更改处理器、平台或编译器的情况。
- Suffix: `Alpha`、`Beta`

## 🚀 自动升级规划

- `Major`版本发生变化，基于[AutoUpdater](http://electron.atom.io/docs/api/auto-updater/)
- `Minor`版本发生变化，预期更新`app.asar`文件包，升级大小可以控制在5-10MB内
- `Build`版本变化规则同`Minor`