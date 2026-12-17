<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/horizon.svg">
  <img src="assets/horizon-animated.svg" width="100%" alt="彗星掠过星空，地球边缘泛着青绿、琥珀和蓝色的光">
</picture>

<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/title-dark.svg">
    <img src="assets/title-light.svg" width="398" alt="囫囵吞桃 · HuLunTunTao">
  </picture><br>
  <sub>计算机科学与技术 · 2023 级本科生　／　<a href="https://github.com/HuLunTunTao?tab=repositories">全部仓库</a>　·　<a href="https://github.com/HuLunTunTao/HuLunTunTao">主页源码</a></sub>
</p>

> <img src="assets/dev.svg" width="75" align="middle" alt="开发中">　**[The Lost Voyager ↗](https://github.com/HuLunTunTao/the_lost_voyager)**　<sub>太空飞船 RPG · Godot 4.x</sub><br>
> 正在开发一款剧情驱动的太空 RPG。玩家驾驶飞船穿行于广袤的星系之间，在太空中享受激烈的战斗与体会感人的故事。智能 NPC 也有自己的目标和故事。<br>
> <sub>战斗测试录屏</sub>　[驾驶视角 ↗](https://github.com/HuLunTunTao/the_lost_voyager/blob/HEAD/docs/images/space_showcase_demo_2.gif)　·　[观战视角 ↗](https://github.com/HuLunTunTao/the_lost_voyager/blob/HEAD/docs/images/space_showcase_demo_1.gif)

<table>
<tr><th width="50%" align="center">GH Find 评分</th><th width="50%" align="center">偏好技术栈</th></tr>
<tr><td align="center">
  <a href="https://ghfind.com/u/huluntuntao?ref=badge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/huluntuntao?theme=dark&amp;lang=zh" />
      <img src="https://ghfind.com/api/card/mini/huluntuntao?lang=zh" alt="开发者评分卡" width="410" align="middle" />
    </picture>
  </a>
</td><td align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg" />
    <img src="assets/stack-light.svg" width="410" align="middle" alt="语言：GDScript、Python、CPP、Golang、C#。框架：Godot、Flutter、FastAPI。Agent：Codex、Grok Build、Grok Bot。" />
  </picture>
</td></tr>
</table>

---

<img width="100%" src="assets/section1.svg" alt="游戏与推理">

<table>
<tr>
<td align="center" width="82"><img src="assets/anji.png" width="56" alt="安济桥成 Logo"></td>
<td><strong><a href="https://github.com/HuLunTunTao/zhaozhou-bridge-game">安济桥成</a></strong>　<sub>Godot 4 · 2D 等距战棋</sub><br>
在修建赵州桥的途中，玩家要根据河岸地形安排站位，利用行动顺序和属性反应化解险情。<br>
<sub><a href="https://github.com/HuLunTunTao/zhaozhou-bridge-game/blob/HEAD/docs/项目介绍.md">游戏介绍</a>　·　<a href="https://github.com/HuLunTunTao/zhaozhou-bridge-game/blob/HEAD/docs/level-design/README.md">关卡设计</a>　·　<a href="https://github.com/HuLunTunTao/zhaozhou-bridge-game/blob/HEAD/docs/验桥日LLM机制.md">验桥日的 LLM 机制</a></sub></td>
</tr>
<tr>
<td align="center" width="82"><img src="assets/xiangqi.png" width="56" alt="3D Godot 象棋 Logo"></td>
<td><strong><a href="https://github.com/HuLunTunTao/3D-Godot-Xiangqi">3D Godot 象棋</a></strong>　<sub>GDScript · Compute Shader</sub><br>
参考 Pikafish 实现的象棋引擎可单独嵌入 Godot 项目。优先用 GPU 推理，失败时切换到 CPU。<br>
<sub><a href="https://huluntuntao.github.io/3D-Godot-Xiangqi/">在线对弈 ↗</a>　·　<a href="https://github.com/HuLunTunTao/3D-Godot-Xiangqi#readme">引擎接入说明</a></sub></td>
</tr>
<tr>
<td align="center" width="82"><img src="assets/chip.svg" width="56" alt="芯片"></td>
<td><strong><a href="https://github.com/HuLunTunTao/moon-ort">moon-ort</a></strong>　<sub>MoonBit · C · ONNX Runtime</sub><br>
在 MoonBit 中用 CPU 运行 ONNX 模型。通过 C API 动态加载运行库。<br>
<sub><a href="https://github.com/HuLunTunTao/moon-ort/tree/HEAD/examples/add_f32">推理示例</a>　·　<a href="https://github.com/HuLunTunTao/moon-ort/tree/HEAD/examples/bench_overhead">大张量性能测试</a></sub></td>
</tr>
</table>

<img width="100%" src="assets/section2.svg" alt="Godot 插件与着色器">

- **[TileMap Layer Baker](https://github.com/HuLunTunTao/tilemap_layer_baker)**　把静态地图图层烘焙成 PNG 背景。[资源库安装 ↗](https://godotengine.org/asset-library/asset/5151)
- **[火山引擎 TTS SDK](https://github.com/HuLunTunTao/godot_volcengine_tts)**　在 Godot 4 中接入字节火山引擎豆包语音合成，为角色对白配音。[资源库安装 ↗](https://godotengine.org/asset-library/asset/5153)

<details>
<summary><b>着色器演示 · 双进度环与受击闪烁</b></summary>

- **[对称像素双进度环Shader](https://github.com/HuLunTunTao/GodotSymmetricPixelatedDualProgressRingShader)　[演示](https://godotshaders.com/shader/symmetric-pixelated-dual-progress-ring/)**　Godot像素风双进度环Shader，可在Godot Shaders查看演示  
  <sub>GDShader</sub>
- **[屏幕受击闪烁Shader](https://github.com/HuLunTunTao/GodotScreenDamageFlashShader)　[演示](https://godotshaders.com/shader/screen-damage-flash-square-gradient-hit-effect/)**　Godot屏幕受击闪烁与方形渐变命中特效Shader  
  <sub>GDShader</sub>

</details>

<img width="100%" src="assets/section3.svg" alt="开源贡献">

**[felinics/Memoh](https://github.com/felinics/Memoh)**　<sub>★ 2,844　·　多智能体协作平台　·　Go / Vue / TypeScript</sub>

将消息通道的媒体读取方式由访问本地目录改为通过 RPC 分块读取服务端文件，恢复分离部署时微信与 QQ 通道的文件发送功能。另修复微信 CDN 上传失败及 HTTP 环境下的剪贴板兼容性问题。

[跨进程媒体读取 #1383](https://github.com/felinics/Memoh/pull/1383)　·　[微信文件上传 #545](https://github.com/felinics/Memoh/pull/545)　·　[剪贴板兼容性 #872](https://github.com/felinics/Memoh/pull/872)

---

**[JevonLee/Stardew](https://github.com/JevonLee/Stardew)**　<sub>★ 93　·　《星露谷物语》复刻项目　·　Godot 4.6 / GDScript</sub>

修复角色进入游戏后直接使用工具导致的移动锁定问题。角色初始化时未设置朝向，导致挥动动作无法匹配对应动画。为角色设置默认朝向后，状态机可在挥动动画结束时正常退出该状态。

[问题记录 #1](https://github.com/JevonLee/Stardew/issues/1)　·　[角色朝向初始化 #2](https://github.com/JevonLee/Stardew/pull/2)

<details>
<summary><b>其他已合并的贡献 · Simple Voice Tools、SchedU</b></summary>


**theforeveriris 的 Simple Voice Tools**　<sub>★ 47　·　实时音高与频谱分析工具　·　React / TypeScript / Web Audio API</sub>

复用音频分析节点，消除麦克风重复采集，并减少组件渲染和画布重建次数。根据 [PR #1](https://github.com/theforeveriris/simple-voice-tools-for-trans/pull/1) 的 macOS Chrome 本地测试记录，交互延迟（INP）从 744 ms 降至 24 ms。

---

**gnahz77/SchedU**　<sub>★ 81　·　课程表应用　·　Flutter / Dart</sub>

校验学期起始日期，将超出可选范围的初始值调整至最近的有效日期，修复日期选择器崩溃问题。[PR #2](https://github.com/gnahz77/SchedU/pull/2)

</details>

<img width="100%" src="assets/section4.svg" alt="课程设计">

**校园二手交易平台**　<sub>《软件工程》课设</sub>

学生在微信小程序里发布闲置、联系卖家、约定交接地点。买家可以上传照片找相似商品，也可以向「问AI」描述需求，从对话里的商品卡片查看在售商品。

图像和文本向量都存放在 PostgreSQL 中，由 pgvector 分别检索。文字搜索同时匹配关键词和语义，再合并两路排名。即使语义检索暂时不可用，关键词搜索仍能返回结果。个性化推荐则根据收藏和购买记录推断偏好。

[微信小程序 · Vue 3](https://github.com/HuLunTunTao/SE_Frontend)　·　[管理端 · React](https://github.com/HuLunTunTao/SE_Admin)　·　[业务 API · Bun / Elysia](https://github.com/HuLunTunTao/SE_Backend)　·　[识图 Worker · Rust](https://github.com/HuLunTunTao/SE_ImageSearch)　·　[邮件服务 · Go](https://github.com/HuLunTunTao/go_email_service)

---

**社区医院就诊管理系统**　<sub>《数据库原理与实践》课设</sub>

同一套 Flutter 客户端按设备开放不同角色。患者在手机上按排班预约、查看处方。桌面端支持医生录入诊断并开方、药剂师按方发药、管理员维护科室和排班。

药剂师确认发药时，系统逐项核对药品库存，扣减相应数量并生成发药记录。处方处理完成后不能重复发药。

[客户端 · Flutter](https://github.com/HuLunTunTao/my_hosp_frontend)　·　[后端 · FastAPI / MySQL](https://github.com/HuLunTunTao/my_hosp_backend)

---

**[数据结构与算法可视化学习平台](https://github.com/wangchenxi1113/algorithm_visualization)**　<sub>《数据结构与算法》实训 · 团队协作</sub>

参与实现链表和栈，在 Flutter 界面中加入题目列表和推荐路径表，方便学习者查看不同解题路径的评分。

[链表](https://github.com/wangchenxi1113/algorithm_visualization/pull/7)　·　[栈](https://github.com/wangchenxi1113/algorithm_visualization/pull/4)　·　[题目列表](https://github.com/wangchenxi1113/algorithm_visualization/pull/31)　·　[路径推荐](https://github.com/wangchenxi1113/algorithm_visualization/pull/26)

<img width="100%" src="assets/section5.svg" alt="更多项目">

<details>
<summary><b>游戏与交互练习 · 飞行、扫雷、打字与背包系统</b></summary>

- **[Godot打字练习](https://github.com/HuLunTunTao/godot_typing)　[体验](https://huluntuntao.github.io/godot_typing/)**　一个基于Godot的打字练习工具  
  <sub>Godot 4 · GDScript · GDShader</sub>
- **[Godot C#扫雷](https://github.com/HuLunTunTao/godot-mine-clearance-dotnet)**　使用Godot .NET实现的扫雷项目  
  <sub>Godot · C#</sub>
- **[The Lost Jet Plane](https://github.com/HuLunTunTao/the_lost_jet_plane)**　使用Godot 4.3制作的2D游戏  
  <sub>Godot 4 · GDScript</sub>
- **[Bullets and UFO](https://github.com/HuLunTunTao/bullets-and-ufo)**　Godot的飞机题材练习项目  
  <sub>Godot · GDScript</sub>
- **[简单Godot背包](https://github.com/HuLunTunTao/sample-godot-inv)**　一个简单的Godot背包系统示例  
  <sub>Godot · GDScript · Python</sub>
- **[C# 2048](https://github.com/HuLunTunTao/Csharp2048)**　使用C#实现的2048小游戏  
  <sub>C#</sub>

</details>

<details>
<summary><b>应用与开发工具 · 记账、笔记、像素素材与部署</b></summary>

- **[AI 记账](https://github.com/HuLunTunTao/account_book_app)**　用 Flutter 和大语言模型实现的记账应用。  
  <sub>Flutter · Dart</sub>
- **[Go Playground for Obsidian](https://github.com/HuLunTunTao/go-playground-plugin-for-obsidian)**　Obsidian 插件，借助 Go Playground 官方 API 在笔记中运行、格式化和分享 Go 代码。  
  <sub>TypeScript</sub>
- **[像素图处理器](https://github.com/HuLunTunTao/pixel_art_processor)　[体验](https://huluntuntao.github.io/pixel_art_processor/)**　在浏览器中去背景、处理精灵图和还原像素网格。  
  <sub>TypeScript · HTML</sub>
- **[VSCode插件：Netlify静态部署工具](https://github.com/HuLunTunTao/NetlifyDeploy)**　不依赖Netlify CLI上传并部署静态项目的 VSCode 插件  
  <sub>JavaScript</sub>
- **[UTF-8转GBK编译包装器](https://github.com/HuLunTunTao/utf8-to-gbk-compiler-wrapper)**　一根很简单的面向编码转换场景的编译包装器，用来给win使用  
  <sub>C++</sub>

</details>

<details>
<summary><b>计算机基础 · CPU 设计、网络通信与数值计算</b></summary>

- **[MinisysCPU](https://github.com/HuLunTunTao/Vivado-MinisysCPU)**　Vivado MinisysCPU相关项目  
  <sub>Verilog · Assembly</sub>
- **[Java UDP聊天室](https://github.com/HuLunTunTao/sample-java-udp-chat-room)**　大一时开发的简单的UDP聊天室  
  <sub>Java</sub>
- **[计算方法课程代码](https://github.com/HuLunTunTao/calculation_method)**　大部分是手写的2024秋《计算方法》课程代码  
  <sub>Python</sub>

</details>

<details>
<summary><b>校园与日常工具 · 论文排版、课程资料与 Minecraft 皮肤站</b></summary>

- **[CAU 论文排版](https://github.com/HuLunTunTao/cau-md2docx)　[体验](https://huluntuntao.github.io/cau-md2docx/)**　把 Markdown 课程报告转换为 Word 文档的纯前端工具/JS脚本。  
  <sub>TypeScript</sub>
- **[THEOL批量下载工具](https://github.com/HuLunTunTao/theol-batch-downloader)**　用于在THEOL平台批量下载资源的浏览器扩展/脚本  
  <sub>JavaScript</sub>
- **[CAU Minecraft皮肤站](https://github.com/HuLunTunTao/tb_cau_skin_site)**　使用PHP编写的简易Minecraft皮肤换肤站  
  <sub>PHP · CSS · Hack</sub>

</details>

<details>
<summary><b>其他 Fork · 3 个仓库</b></summary>

- [Qwerty Learner](https://github.com/HuLunTunTao/qwerty-learner) 修复了深浅色切换问题，PR没有被上游 Maintainer 看到...
- [北京浮生记Godot复刻](https://github.com/HuLunTunTao/Nivdc-BeijingFuShengJi-Godot) 添加了对输入数字的合法性检测机制
- [XCodeReviewer](https://github.com/HuLunTunTao/XCodeReviewer) 增强了对更多语言的支持，优化任务管理，优化UI

</details>

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/footer.svg">
  <img src="assets/footer-animated.svg" width="100%" alt="深桃色太阳与一弯新月从地球两侧露出，流星划向深空">
</picture>

<p align="right"><sub>头像出自《天使降临到了我身边！》 · <a href="https://zh.moegirl.org.cn/%E5%A7%AC%E5%9D%82%E4%B9%83%E7%88%B1" title="姬坂乃爱">姬坂乃爱</a></sub><br>
<sub>头尾图灵感 · Don Pettit 摄于国际空间站的地球气辉与紫金山－阿特拉斯彗星（2024.09） · <a href="https://x.com/astro_Pettit/status/1837863486015131799">原图</a></sub><br>
<sub>本文档更新于 2026-12-14</sub></p>
