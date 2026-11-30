# DPSknights · 纵横

《明日方舟》非官方干员伤害计算器。可设置干员练度、敌方防御与法抗、肉鸽藏品、卫戍协议增益和相应的生效条件，查看逐击伤害、元素损伤积累、治疗与回费，并在同一场景下比较多个方案。

干员选择器包含国服 438 名可获得干员，计入阿米娅的两个升变后共 440 个形态。可按星级、职业和实装年份筛选，同期按 PRTS 编号倒序。一至五星的普攻、技能和模组按核验进度开放，详情见站内「机制与数据」。

卫戍协议按装备、分队、盟约、干员特质等来源选择增益。可分别设定人数和累计层数，按普通或精锐棋子比较本体输出。

[打开计算器](https://an-314.github.io/DPSknights/) · [莫菲丝上线前预演](https://an-314.github.io/DPSknights/#preview-morpheus)

莫菲丝的[血狼测评口径](https://an-314.github.io/DPSknights/#preview-morpheus-wolf)按作者的上线前条件复算各技能，曲线可查看敌方法抗 0–100 时的逐击伤害和三技能主目标总伤、DPS。[自定义推演](https://an-314.github.io/DPSknights/#preview-morpheus-simulation)可调整卡尔顿站位、逐目标法抗无视和噩梦惊醒条件。

## 站点与依赖

本仓库保存可直接部署的静态版本。浏览器在本地执行模拟，方案保存在访问者的浏览器中。可通过 GitHub Pages 从 `main` 分支的根目录发布，也可将同一组文件托管在其他静态服务器。

React、React DOM、Scheduler、Apache ECharts、ZRender、Lucide React 和 tslib 随站点提供。访问时无需安装游戏或运行其他服务。[第三方软件声明与许可证](THIRD-PARTY-NOTICES.txt)

干员头像按游戏 ID 从固定版本的社区图源加载，游戏美术权益归原权利人。图源暂时不可用时显示干员名字首字。肉鸽图鉴默认加载对应的游戏贴图。国服图源及灰蕈迷境历史图鉴均在站内标注。页顶的「本机贴图」可覆盖在线头像与图标。[肉鸽图片来源](https://github.com/ArknightsAssets/ArknightsAssets2/tree/727b9742c9f09db96e5365edfda5188752a8ab5e) · [灰蕈迷境历史图鉴](https://prts.wiki/w/刻俄柏的灰蕈迷境/收藏品图鉴) · [头像来源与维护说明](https://github.com/yuanyan3060/ArknightsGameResource/tree/50032de7655f9a9208cecd72dfa07a9ee2af1f65)

游戏名称及相关权益归相应权利人。参数来自国服游戏数据和公开版本快照，模型另参考 PRTS 与 tomimi.dev 的机制研究。[明日方舟官网](https://ak.hypergryph.com/) · [游戏数据镜像](https://github.com/Kengxxiao/ArknightsGameData) · [PRTS](https://prts.wiki/) · [tomimi.dev](https://tomimi.dev/)
