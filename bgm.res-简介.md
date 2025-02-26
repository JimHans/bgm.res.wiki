# 🧾简介

bgm.res是一个基于`Electron`原生框架，使用<a href="https://bgm.tv/">Bangumi番组计划</a>api作为作品识别接口的轻量、多功能、现代化的桌面本地动画资源管理客户端。

*本软件仍处于测试阶段，功能仍旧不稳定且版本更迭频繁，请酌情试用，感谢。正式版本发布时间待定。*

---
该客户端适用于以下场景：
- ✅ 使用计算机硬盘或NAS存储与播放本地动画资源的用户
- ✅ 拥有适中的动画资源库规模（一般在3000部以内）
- ✅ 使用NAS存储动画资源，但通过SMB、WebDAV等目录共享方式播放的用户
- ✅ 不希望花费时间调整emby/jellyfin或对其媒体播放器播放效果不满意的用户
- ✅ 希望接入bangumi番组计划数据库来获取本地动画信息的用户
- ✅ 期望在播放动画时链接bangumi实现进度同步点格子功能的用户

暂不适用于以下情景：
- ❌ 已经使用emby等媒体库管理软件管理媒体，且媒体未通过目录共享挂载在计算机上
- ❌ 拥有太多媒体资源（3000+部），bgm.res暂时可能过于卡顿，我们正在尝试通过诸多方式来提升性能，请耐心等待后续升级。
- ❌ 在动画资源外，还需要管理游戏、漫画、小说等资源库的用户。bgm.res在当前（至少在1.5版本以内）没有对它们的识别支持。

## 💻软件截图
<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/JimHans/bgm.res/master/screenshots/screenshot1.png" alt="Screenshot 1" style="width: 100%;"></td>
    <td><img src="https://raw.githubusercontent.com/JimHans/bgm.res/master/screenshots/screenshot2.png" alt="Screenshot 2" style="width: 100%;"></td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/JimHans/bgm.res/master/screenshots/screenshot3.png" alt="Screenshot 3" style="width: 100%;"></td>
    <td><img src="https://raw.githubusercontent.com/JimHans/bgm.res/master/screenshots/screenshot4.png" alt="Screenshot 4" style="width: 100%;"></td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/JimHans/bgm.res/master/screenshots/screenshot5.png" alt="Screenshot 5" style="width: 100%;"></td>
    <td><img src="https://raw.githubusercontent.com/JimHans/bgm.res/master/screenshots/screenshot6.png" alt="Screenshot 6" style="width: 100%;"></td>
  </tr>
</table>

# 🎰 当前支持功能
<table >
<tr><td style="vertical-align: top;">

**本地番剧扫描与匹配**
- [x] 添加本地作品库文件夹，自动扫描作品
- [x] 内置高级刮削器，支持开箱即用的自动作品匹配，匹配成功率超过80%
- [x] 动态更新媒体库
- [x] 自定义刮削匹配与排除项
- [x] 自动匹配bangumi番组计划数据库作品信息
- [x] 支持媒体库自动递归扫描
- [x] 支持新番自动扫描更新EP
- [x] 支持特典扫描

</td><td style="vertical-align: top;">

**本地番剧管理**
- [x] 作品库作品全局搜索
- [x] 手动作品添加，添加作品库外作品
- [x] 手动作品屏蔽，屏蔽指定作品
- [x] 手动作品编辑，手动纠正作品信息，作品章节，添加SP章节等
- [x] bangumi账户活动主页
- [x] 支持海报生成分享
- [x] 支持BDMV格式扫描与显示适配
- [x] 支持媒体库自定义排序
- [ ] *支持作品合集创建*
- [ ] *支持媒体库排版样式更换*

</td></tr>
<tr><td style="vertical-align: top;">

**最近观看汇总**
- [x] 首页展示最近观看作品信息
- [x] 首页支持继续播放本话或播放下一话
- [x] 支持离线存储部分最近观看数据
- [x] 媒体库支持记录最近观看的30部作品信息

</td><td style="vertical-align: top;">

**做种管理集合**
- [x] 合入qBittorrnet Web UI展示位，支持链接qBittorrnet管理做种
- [x] 自动检测Web UI联通情况
- [ ] *基于Web API的全新管理UI*
- [ ] *Web UI支持自动登录*

</td></tr>
<tr><td style="vertical-align: top;">

**本地番剧观看**
- [x] 查看作品简介，评分，相关作品，好友评价，标签与制作、角色信息等
- [x] 查看章节信息与讨论
- [x] 自定义作品封面与信息
- [x] 支持显示作品科学排名信息
- [x] 作品评分分段显示与标准差计算
- [x] 自动或手动记录作品观看进度
- [x] 作品简介翻译
- [x] 内置mpv播放引擎，支持单独更新播放器，mpv默认内置Anime4K。
- [x] 支持自定义mpv配置文件
- [x] 支持调用外部播放器播放
- [x] 支持随时记录当前播放位置断点播放

</td><td style="vertical-align: top;">

**界面**
- [x] WinUI 3风格设置界面
- [x] 自定义背景图
- [x] 首页支持跟随播放进度的动态背景
- [x] 全局生效自定义主题色
- [x] 全局高斯模糊效果，非线性动画
- [x] 每日番剧时间表显示
- [x] OOBE开箱指南
- [x] 全局Mica/Acrylic效果
- [x] 适用于低性能设备的性能模式

</td></tr>
</table>