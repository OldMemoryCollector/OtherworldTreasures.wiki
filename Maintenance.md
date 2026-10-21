# 图鉴维护

[返回首页](Home)

图鉴快照与维护工具位于 F:/Project/塔2模组附属内容/07_工程配套/异次元乱入/，不放入 Godot 工程。发布页位于独立的 GitHub Wiki 仓库。

先用隔离测试实例运行外部 ExportCatalog.cs.txt 导出 catalog.json 和 images，再运行外部 build-wiki.mjs。生成前要求导出错误数为0；发布前检查条目数量、图片与所有内部链接。

图片链接固定指向迁移前已存在的提交，移动本地资料与删除主分支快照不会使图鉴图片失效。
