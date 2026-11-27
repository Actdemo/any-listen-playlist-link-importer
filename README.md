# playlist-link-importer（歌单导入扩展）
Any Listen 原生扩展，通过新增远程列表导入网易云音乐和 QQ 音乐的公开歌单。扩展使用 Any Listen 的远程列表提供器接口，保留歌单平台来源和歌曲 ID，用户可通过列表同步更新内容。
## 安装和使用

1. 在 Any Listen 中打开“扩展管理”，选择从本地安装扩展。
2. 选择 build/playlist-link-importer_v1.0.0.alix。
3. 在“新建列表”中选择“远程列表”，再选“网易云音乐歌单链接”或“QQ 音乐歌单链接”。
4. 输入列表名称，粘贴分享链接并确认。

导入时需要填写一次列表名称和链接。列表会在创建后自动读取并出现在列表中，之后可按 Any Listen 的远程列表同步操作刷新。

已支持的常见格式包括：

- 网易云音乐 music.163.com/#/playlist?id=... 和 y.music.163.com/m/playlist?id=...
- QQ 音乐 y.qq.com/n/yqq/playlist/...、y.qq.com/n/yqq/playsquare/... 和 i.y.qq.com 分享页

网易云音乐或 QQ 音乐短链接会尝试展开。扩展读取公开歌单元数据并支持分页导入。下架或无法读取歌曲可能显示为信息暂不可用。播放能力由 Any Listen 中安装的相应音乐源提供。
