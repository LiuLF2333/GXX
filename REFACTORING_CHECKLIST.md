# GXX 源码重构详细清单

> 本清单根据 `Source/`、`Component/`、工程配置及源码文件的实际盘点制定，与 [重构计划书](REFACTORING_PLAN.md) 配套使用。它是带验收条件的工作清单，不代表已完成构建或兼容性认证。
>
> **目标环境：** Embarcadero RAD Studio 37.0（Delphi 37.0）；本机编译器文件版本 `37.0.60952.8797`。每项完成后记录提交号、构建配置/平台、测试证据和遗留风险。不要只勾选而不保留结果。

## 0. 清单使用规则

- 状态：`[ ]` 未开始，`[x]` 已完成且有验证证据，`[!]` 被外部条件阻塞；此版所有实施事项均为 `[ ]`。
- 优先级：`P0` 构建/资料/数据安全阻塞；`P1` 核心协议、数据库和运行可靠性；`P2` 可维护性与自动化验证；`P3` 低风险整理。
- 范围标记：`核心` 表示正式游戏/服务应用；`配套` 表示编译所需组件/公共库；`样例` 表示 demo、工具或第三方示例，须先确认是否属于交付范围。
- 先建立基线，再改行为。不要用一次全仓库格式化、编码转换、重命名或依赖替换代替重构。
- 每轮以一个任务 ID 为边界，完成后立即独立验收并创建一个 Git 提交；不积攒多个轮次、不夹带无关修改。开始下一轮前，上一轮提交必须已生成。
- 若本轮实现受阻，记录原因与下一步，不勾选完成；可以单独提交本轮形成的诊断/文档结果，但不提交未验证功能改动，也不创建空提交。
- 每轮提交前必须更新根目录 `README.md` 的“当前状态”，简要记录本轮实际进度、未完成/阻塞项及验证边界；README、清单和代码事实须一致。
- 每个实现任务的验收记录至少包含：受影响工程、Delphi 37.0 版本、Win32/Win64（如适用）、Debug/Release、构建输出、测试结果、未覆盖项和对应提交哈希。
- GitHub 推送也是本轮交付要求时，先在本地提交，再推送对应分支并核验远端哈希；网络失败时如实报告，保留本地提交且不覆盖远端历史。

## 1. 实际仓库基线（盘点结果）

| 范围 | 实际内容 | 重构注意事项 |
|---|---|---|
| `Source/` | 1,494 个文件、591 个 `.pas`、120 个 `.inc`、47 个 `.dpr`、33 个 `.dproj`、10 个 `.dpk`、5 个 `.groupproj`、14 个 `.bpr`、12 个 Lazarus `.lpi` | 47 个 `.dpr` 不能当成 47 个生产应用：含 Delphi/Kylix 样例、工具及 DLL demo。先确定正式入口清单。 |
| `Source/` 中心服务 | 客户端 `Client-HGE`；服务端/网关 `DBServer`、`GameCenter`、`LogDataServer`、`LoginGate`、`LoginSrv`、`M2Engine`、`RunGate`、`SelGate` | 这 9 个主要入口均有 `.dpr`；其中多数旧 `.dproj` 声明 `AnyCPU`、`DCC32` 和 `<Version>7.0</Version>`。它们的实际 Delphi 37.0 状态必须实测。 |
| `Source/Common/` | 35 个 `.dpr`，但多数位于 FastMM、LockBox2、RSA、AliyunSDK 等 demo/工具/示例目录；只有 14 个配有同名 `.dproj` | 逐项确认用途后再决定是否迁移。LockBox/Kylix 等历史样例不应阻塞核心应用构建。 |
| `RunGate/` | 生产入口 `RunGate.dpr`；两个 demo 入口 `Demo/ClientPlug/ClientPlug.dpr` 与 `Demo/RungatePlug/RunGatePlug.dpr`。另有 `RunGate_LEG.dproj`，但其 `MainSource` 指向的 `RunGate_LEG.dpr` 在仓库中不存在。 | 先确认 LEG 是否遗漏源码、过期工程或应从构建范围移除；不可用生成一个空入口来“修复”。 |
| `Component/` | 18 个目录，涵盖多版本 UI/数据库/网络组件、引擎、源码包及示例；包括两套 VirtualTreeView、Raize、VCLZip、Mir2Ctrls、JSocket、SQLite/MySQL wrapper、pLua 等 | 目录名或旧版安装说明不能证明 Delphi 37.0 兼容。逐个记录来源/版本/许可证、实际引用、所需架构及构建结果。 |
| 已有二进制/生成物 | `Source/` 下有约 40 个 `.obj`、2 个 `.bpl`、10 个 `.exe`、27 个 `.dll`；`Component/` 也含大量旧 `.dcu`、`.obj`、`.bpl`、`.exe`、`.dll`。 | 先分类：必需运行库/打包资源、可重建产物、历史样例输出、闭源依赖；不批量删除或单纯因扩展名忽略。 |
| 目标构建环境 | 仓库主目标固定 RAD Studio 37.0 / Delphi 37.0 | 第三方源码、旧 `.bpl/.dcp/.dcu/.obj` 不自动兼容；使用独立输出目录从源码重建。 |

**主要核心工程文件：**

- 客户端：[Client.dpr](Source/Client-HGE/Client.dpr)、[Client.dproj](Source/Client-HGE/Client.dproj)；另有客户端编辑工具 [GuiEdit.dpr](Source/Client-HGE/DxComponent/GuiEdit.dpr) / [GuiEdit.dproj](Source/Client-HGE/DxComponent/GuiEdit.dproj)。
- 服务端/网关：[DBServer.dpr](Source/DBServer/DBServer.dpr)、[DBServer.dproj](Source/DBServer/DBServer.dproj)；[GameCenter.dpr](Source/GameCenter/GameCenter.dpr)、[GameCenter.dproj](Source/GameCenter/GameCenter.dproj)；[LogDataServer.dpr](Source/LogDataServer/LogDataServer.dpr)、[LogDataServer.dproj](Source/LogDataServer/LogDataServer.dproj)；[LoginGate.dpr](Source/LoginGate/LoginGate.dpr)、[LoginGate.dproj](Source/LoginGate/LoginGate.dproj)；[LoginSrv.dpr](Source/LoginSrv/LoginSrv.dpr)、[LoginSrv.dproj](Source/LoginSrv/LoginSrv.dproj)；[M2Server.dpr](Source/M2Engine/M2Server.dpr)、[M2Server.dproj](Source/M2Engine/M2Server.dproj)；[RunGate.dpr](Source/RunGate/RunGate.dpr)、[RunGate.dproj](Source/RunGate/RunGate.dproj)；[SelGate.dpr](Source/SelGate/SelGate.dpr)、[SelGate.dproj](Source/SelGate/SelGate.dproj)。

## 2. P0：建立目标构建基线和修复工程清单

### 2.1 生产工程与目标矩阵

- [ ] **BLD-01｜核心工程清册**：建立可维护的 manifest，列出上述 9 个正式 `.dpr/.dproj` 对、入口、产物名、Debug/Release、所需组件、目标 OS/位数和负责人。将 `GuiEdit`、两个 RunGate 插件 demo、公共库 demo、第三方示例单列，不和生产服务混算。
  - 验收：清册中每个入口均有“核心/配套/样例/排除”分类及理由；对工程集计数可由脚本重算。
- [ ] **BLD-02｜平台支持决策**：分别为 Client-HGE、DBServer、GameCenter、LogDataServer、LoginGate、LoginSrv、M2Engine、RunGate、SelGate 记录业务需要的 Win32/Win64 目标；不要仅从 `.dproj` 的 `AnyCPU` 或 M2 的平台配置推断成品已支持。
  - 验收：每个核心工程有目标位数及依赖支持证据；明确无法支持的目标和原因。
- [ ] **BLD-03｜RAD Studio 37.0 干净构建**：先完成 `BLD-04` 的缺失引用归类，再从依赖最少且阻塞已解决的核心服务中选择首个探测对象，在独立 Win32 输出目录下，用 `dcc32`/MSBuild 完整构建；保存第一条编译错误和环境信息。随后逐工程完成构建矩阵。
  - 验收：记录 IDE/编译器文件版本 `37.0.60952.8797`、完整命令、必需组件/环境变量、成功或失败日志；不要复用旧 DCU。
- [ ] **BLD-04｜编译入口和源码路径一致性**：核对每个核心 `.dpr` 的 `uses ... in 'path'`、`.dproj` 的 `MainSource`、`DCCReference`、资源文件路径和搜索路径。静态引用检查已发现下列路径需先核实：
  - `Client.dproj/.dpr`：`..\..\Common\CheckUnit.pas`、`..\..\Common\MemoryStreamEx.pas`、`..\..\Common\openssl\cTypes.pas`、`..\..\Common\openssl\openssl.pas`、`..\Common\SocketBuffers.pas`、`..\Common\UnitOSVersion.pas`、`GUI\MirReturn\ReturnWindowsDlg.pas`、`GUI\Mirs\MirsWindowsDlg.pas`、`Component\HGE FOR DELPHI7\Source\HGE*.pas` 等显式引用；公共单元真实根目录是 `Source\Common`，而 HGE 路径在仓库中缺失。
  - `M2Server.dproj/.dpr`：`..\..\Common\CheckUnit.pas`、`EncodingHelper.pas`、`MemoryStreamEx.pas` 解析到仓库外的 `Common`；同名单元实际位于 `Source\Common`。
  - `LoginGate.dproj`：`..\Common\MD5.pas`、`..\Common\uTeaSet.pas` 和 `uTest.pas` 引用未解析；`SelGate.dproj` 有 `..\Common\MD5.pas` 未解析。逐条确认是失效的项目登记、遗漏源码还是单位可由其它路径提供。
  - `RunGate_LEG.dproj`：`MainSource=RunGate_LEG.dpr`，但该文件不存在；单独按 BLD-05 处置。
  - 其它生产 `.dpr` 的简单显式源码引用检查未发现缺项，但这不代表 MSBuild 搜索路径、包和资源依赖已全部验证。
  - 验收：生成可复现的缺失/错误路径报告；调整后所有保留的源码相对引用均可解析到仓库中的真实文件，或被登记为明确的外部 SDK 依赖；干净构建通过或阻塞项有证据和处理决定。
- [ ] **BLD-05｜LEG 旧工程处置**：调查 [RunGate_LEG.dproj](Source/RunGate/RunGate_LEG.dproj) 对缺失 `RunGate_LEG.dpr` 的引用及 `D:\MirServer\RunGate` 输出配置。确认是否遗漏必要源码、此工程已被 `RunGate.dpr` 替代、或只需从构建清单撤出。
  - 验收：由项目范围决定保留/恢复源码/弃用；有证据、有清册变更和迁移说明，且不产生伪造的占位程序。

### 2.2 明确已发现的工程配置问题

- [ ] **BLD-06｜Client 失效/外部依赖核验**：[Client.dproj](Source/Client-HGE/Client.dproj) 引用了 `Component/HGE FOR DELPHI7`、`Component/dspack2.3.4`、`Component/qrencode` 等旧目录，其中 HGE、DSPack、qrencode 在当前仓库未找到；配置中还引用 `Source/Common/openssl` 等未发现路径。`Client.dpr` 的若干显式单元路径使用 `..\..\Common`，从客户端目录解析后不在 `Source/Common`。逐条判断缺失代码、外部 SDK、无效历史引用或误写路径。
  - 验收：依赖表为每个缺项指定来源、许可、版本、平台和处置；有源码的引用改到仓库实际路径；缺失的强依赖经可追溯方式提供，或者明确将客户端排除出当前可构建基线。
- [ ] **BLD-07｜Client 本机输出/设计期配置**：[Client.dproj](Source/Client-HGE/Client.dproj) 的 Debug 输出指向 `D:\GxxGames\上古战记`，部分包排除项指向 `C:\Program Files (x86)\Raize\RC5`。将调试/Release 输出移至独立的可重建目录；按源码依赖处理设计期包配置，不要求运行时项目依赖开发机注册的包路径。
  - 验收：新工作区构建不读写游戏安装目录、Raize 安装目录或用户文档目录。
- [ ] **BLD-08｜GuiEdit 独立工具核验**：[GuiEdit.dproj](Source/Client-HGE/DxComponent/GuiEdit.dproj) 中存在 `D:\Source\Component\Asphyre5...` 和 `D:\Source\Common` 等路径以及历史包引用。决定该工具是否属于首期；列出实际使用的 Asphyre/设计期包与可复现的替代路径。
  - 验收：作为配套工具时可在声明的 RAD 37.0 环境独立构建；否则从核心验收矩阵剔除并记录。
- [ ] **BLD-09｜M2 打包事件与发布目录**：[M2Server.dproj](Source/M2Engine/M2Server.dproj) 将 Win32/Win64 产物重命名，并调用 `D:\upx-5.0.0-win64\UPX.EXE`；DeployFile 中包含 `D:\` 与 `H:\Gxx\...` 本机目录。先证明该压缩/复制是开发构建还是正式发布所必需，再改成显式可选的发布脚本与参数。
  - 验收：无 UPX 也能完成普通编译；发布脚本缺少工具时有明确错误，不静默错包；Win32/Win64 输出独立且不触碰开发机专属目录。
- [ ] **BLD-10｜旧包名和设计期包引用**：审阅 [M2Server.dproj](Source/M2Engine/M2Server.dproj)、[GuiEdit.dproj](Source/Client-HGE/DxComponent/GuiEdit.dproj) 等清单中的 IntraWeb 50/70、Rave50、DelphiX_for7、Install、MirGame、Raize 等 package IDs。逐一定位引用是否仍被 `.dpr/.pas/.dfm` 使用、在 Delphi 37 是否存在及其许可证/替代方案。
  - 验收：核心运行工程仅保留经验证的依赖；设计期包不被错误塞入运行包列表；无法迁移项有隔离/替换/范围排除决定。
- [ ] **BLD-11｜旧工程配置归一化**：主服务大多在 `.dproj` 中保留 Delphi 7/Win32/DCC32 风格，`M2Server.dproj` 则有 Win32/Win64 与不同配置。为 Delphi 37.0 建立受控的 Debug/Release 配置和平台矩阵，但保留可追溯的原始配置作为迁移参考。
  - 验收：新配置可直接打开并生成唯一可辨认的输出目录；旧配置的编译定义、堆管理、优化/调试符号和版本信息均有对照表。
- [ ] **BLD-12｜产物与用户状态**：检查根目录 [`.gitignore`](.gitignore) 与各工程输出规则。仓库含大量旧 `.exe/.dll/.bpl/.dcp/.obj/.dcu/.res`；先识别 DLL payload/资源输入与真正的生成物，再决定忽略、从干净区重建或保留。
  - 验收：Debug/Release、Win32/Win64 输出互不污染；清理脚本只删除专用构建目录；有一份带分类的二进制清册，未删除运行所需 DLL/资源。

## 3. P0：第三方组件和许可证/兼容性清单

- [ ] **CMP-01｜组件使用图**：从各 `.dproj` 的 `DCC_UnitSearchPath`/`DCC_UsePackage`、`.dpk` `requires/contains`、`uses`、DFM 序列化类以及部署 DLL，建立“核心工程 → 组件版本/源码 → 平台 → 许可证”图。
  - 验收：列清所有实际强依赖、仅设计期依赖、未引用组件和外部二进制；版本冲突可追踪到具体目录。
- [ ] **CMP-02｜清理多版本并作选择（不立即删除）**：对 `VirtualTreeViewV5.5.3` 与 `VirtualTreeViewV6.7`、`Raize.v5.4` 与 `Raize Components 6.2.3`、`VCLZip.Pro.v3.05.b1.FS.D7` 与 `VCLZipPro`，检查核心 `.dproj` 搜索路径和 DFM 属性，选择每个核心工程的规范版本并记录选择理由。
  - 验收：一个工程不会因搜索路径顺序偶然载入不同主版本；版权/授权允许随代码库发布或有外部安装说明。
- [ ] **CMP-03｜JVCL/JCL**：审核 `Component/JVCL349CompleteJCL27-Build5676/` 的真实版本、包清单、依赖顺序和许可证。盘点能找到 JCL/JVCL `d23` 工程但未找到 `d24` 工程；包目录的支持代际只能作为调查线索，不作为 Delphi 37 兼容结论。按“JCL 运行包 → JVCL 运行包 → 所需设计期包 → 使用该组件的应用”逐步试建；不要将旧预编译 BPL 作为 Delphi 37 成果。
  - 验收：得到 Delphi 37.0 实建清单；不支持的包及其调用点有替代或排除方案。
- [ ] **CMP-04｜JSocket / Mir2Ctrls 双目录**：比较 `JSocket` 与 `JSocket64`、`Mir2Ctrls` 与 `Mir2Ctrls64` 的源码/包差异，追踪 M2 Win32/Win64 搜索路径后分别全新构建。
  - 验收：决定共享源码/平台分支/独立版本策略；所有二进制按目标重建并归档日志，避免跨位宽载入 DCU/BPL/OBJ。
- [ ] **CMP-05｜数据库组件和驱动**：核查 `ASqlite3Components 200902A`、`SQLite3Wrap`、`MySqlWrap`、`KbmMemTable Professional v7.71` 和 SQL 相关目录；确认代码版本、静/动态链接选择、SQLite/MySQL DLL、ABI、线程安全、许可与支持平台。
  - 验收：Win32/Win64 驱动版本与应用兼容关系有测试记录；源码不可得或许可不明确的二进制被标示为受控外部依赖。
- [ ] **CMP-06｜图形/网络/压缩组件**：审查 GDI+Plus、HGE、DSPack、JSocket、VCLZip、SynEdit、VirtualTreeView 及编译前/后工具。HGE/DSPack 等在 Client 配置中被引用但不在当前组件树发现，需追溯原始来源。
  - 验收：每个实际使用组件都有本地源文件或可再现的外部获取说明、许可和 Delphi 37 构建结论。
- [ ] **CMP-07｜Lua 插件链路**：核查 `Component/pLua`、`Source/M2Engine/LuaScript`、服务使用的 Lua DLL/脚本入口，确认 Lua VM 版本、调用约定、32/64 位 DLL 和脚本行为。
  - 验收：为脚本接口设置黄金输入/输出与异常用例；Win32/Win64 插件 ABI 经单独验证。
- [ ] **CMP-08｜构建依赖分类表**：对每项依赖标记 `源码可重建`、`源码可修补`、`闭源需外装`、`运行时输入`、`历史样例`、`待清理`；对组件 README/版本名仅作为线索，必须由实际包构建确定 Delphi 37 兼容性。
  - 验收：清册包含来源/版本、许可证、实际引用工程、编译器版本、目标平台、状态、替代方案。
- [ ] **CMP-09｜LockBox CLX 分支裁定**：检查 [tplockboxr.dpk](Source/Common/LockBox2/packages/tplockboxr.dpk) 与 [tplockboxd.dpk](Source/Common/LockBox2/packages/tplockboxd.dpk)，其依赖包含 `visualclx`、`baseclx`（设计包另依赖 `dataclx`、`designide`），与现代 VCL 运行环境不同。确认这两个根包是否被任何生产工程/工具引用；若不使用，标记为历史/非首期包；若仍使用，需明确以 XE2/XE3 等目录下独立 VCL 包分支作为候选，并实际验证，不要把 CLX 包依赖机械替换为 VCL。
  - 验收：生产依赖图无意外 CLX 根包依赖；纳入范围的 LockBox 版本与应用、序列化和加密样例有 Delphi 37.0 构建/回归结论。

### 3.1 Component 目录兼容性核查表（静态资料结果，不代表构建通过）

| 实际目录 | 文件中可见的版本/支持资料 | 针对 Delphi 37 的下一步 |
|---|---|---|
| `ASqlite3Components 200902A` | Readme 标识 2009.02.A；包中有 D4/D5、C++Builder、D100 时代的工程。 | 查明生产调用点、SQLite 源码/二进制来源及许可证；验证旧 VCL/Unicode 假设和 Win32/Win64 ABI。 |
| `GDI+Plus` | 有 `pas/` 单元和大量 GDI+ demo；没有顶层安装包或明确的支持版本说明。 | 按实际引用分类 runtime/demo；选生产调用单元独立在 37.0 编译并核验 GDI+ 结构声明。 |
| `JSocket`、`JSocket64` | 两套目录均有 DPK/DPROJ；个别工程保留 RAD Studio 5.0 BPL 路径，无已核实的支持说明。 | 比较源码差异与平台分支，分别干净构建 Win32/Win64；去除 IDE 硬路径。 |
| `JVCL349CompleteJCL27-Build5676` | JVCL/JCL 内的版本公告与 installer/readme 对版本、支持范围并不完全一致；包目录包含较新历史代际，如 `d23`，未发现可据此宣称支持 37.0 的证据。 | 先确认源码修订/授权和真实依赖；按 JCL→JVCL 顺序试建核心所需 runtime 包，再评估 design package。 |
| `KbmMemTable Professional v7.71` | 有 D2009、D2010、XE 到 XE10 命名的 package 工程。 | 核验供应商授权与当前支持；选核心调用的 runtime 包，优先实际编译与数据行为测试。 |
| `Mir2Ctrls`、`Mir2Ctrls64` | 两目录均有 `Mir2Pack` 包；文件清单含 design-time/历史 VCL package 依赖及旧 RAD Studio 5.0 路径。 | 对比版本差异；分离 design/runtime；核验 Win32/Win64 依赖与窗体序列化组件属性。 |
| `MySqlWrap` | 有 Pascal 源码，含 `MySQLDataBase - 副本.pas`；未见配套包或支持文档。 | 判定规范源码/重复文件，定位实际 MySQL client library、版本、位数与分发要求。 |
| `pLua` | README 提及 XE2 或更高、Lua 5.1.4 测试；本目录存在源码和 demo。 | 把 README 当历史线索；实测 Delphi 37 编译、Lua ABI、脚本兼容和 Win32/Win64 动态库。 |
| `Raize Components 6.2.3` | Readme 的支持列表截至 Tokyo（10.2）。 | 不把“旧版范围内可用”外推到 37.0；核对 vendor 更新/授权及 DFM 属性迁移。 |
| `Raize.v5.4` | Readme 列出 Delphi 7 到 XE 的历史支持范围。 | 与 6.2.3 分开管理；确定核心工程是否还需要此分支，避免包版本混装。 |
| `SQLite3Wrap` | 有 SQLite wrapper、按 SQLite 3.25.2/3.27.1 标记的静态 OBJ 和示例压缩包；未见配套包/支持说明。 | OBJ/DCU 不能视为 37 成果；追溯对象编译器/架构/SQLite 版本，优先从已确认源代码重编。 |
| `SynEdit-master-XE10` | README 描述 source-only 与 Win32/Win64；目录名指向历史代际，但未给出 37.0 保证。 | 只纳入实际使用的编辑器控件和设计期注册包；验证 DFM 属性/编辑行为及两平台源码构建。 |
| `VCLZip.Pro.v3.05.b1.FS.D7` | 目录和包名标记 Delphi 7；Readme 为 2003 年前后的历史版本。 | 核实是否仍用于部署或是否仅遗留搜索路径；确认授权和替代路线后再改。 |
| `VCLZipPro` | 多个 DPK/DPROJ 目标大致止于 XE2；Readme/package 的 4.60 与 4.51 版本标识不一致。 | 核实实际版本和生产工程使用者；不要复用提交的旧 BPL/DCP；准备压缩/解压样例验证格式兼容。 |
| `VirtualTreeViewV5.5.3` | 安装资料列 Delphi 7 到 XE7 的历史版本。 | 与 V6.7 分开做应用引用/DFM 盘点；确定仍使用 V5.5 的工程和替换成本。 |
| `VirtualTreeViewV6.7` | 安装说明称 XE3 及以上；实际 package 目录约到 RAD Studio 10.2，变更记录将 6.7 称为开发版。 | 不能将 “and higher” 当作 37.0 验证；干净编译所需 runtime/design 包并验证旧 DFM。 |

以上版本信息来自组件目录内的命名、说明文件和包文件，不构成当前供应商支持状态、许可证结论或 RAD Studio 37.0 兼容性判断。

## 4. P1：服务边界、协议和网关代码

### 4.1 LoginGate 与 SelGate：先对比再提取共享代码

文件级哈希盘点发现 [LoginGate](Source/LoginGate/) 与 [SelGate](Source/SelGate/) 有 29 个同相对路径的 Pascal/INC/DFM 文件，其中 12 个字节内容完全相同、17 个存在差异。相同文件包括 `FixedMemoryPool.pas`、`IOCPManager.pas`、`IPAddrFilter.pas`、`LogManager.pas`、`SimpleClass.pas`、`SyncObj.pas`、`ThreadPool.pas`、`WinSock2.pas` 及四个 winsock include；`AppMain`、`ClientSession`、`ClientThread`、`ConfigManager`、`GeneralConfig`、`PacketRuleConfig`、`Protocol`、`SendQueue`、`SHSocket` 等则有差异。

- [ ] **NET-01｜协议基线**：对照 [LoginGate.dpr](Source/LoginGate/LoginGate.dpr)、[SelGate.dpr](Source/SelGate/SelGate.dpr) 及 [Protocol.pas](Source/LoginGate/Protocol.pas)、[Protocol.pas](Source/SelGate/Protocol.pas)、`ClientSession.pas`、`ClientThread.pas`、`SendQueue.pas`、`SHSocket.pas`。记录包头、长度、校验、字节序、加密/压缩、版本协商、断线/重连和错误码。
  - 验收：建立可复现协议样例与黄金报文；重构前后相同输入字节流解析结果一致。
- [ ] **NET-02｜Login/Sel 差异审查**：逐个审阅 17 个不同的配对文件，注明每个差异是业务差异、协议差异、历史修复还是偶然漂移。先建立角色/网关差异表，再决定哪些代码可抽入 `Source/Common`。
  - 验收：共享抽象不隐藏 LoginGate 与 SelGate 的协议/状态差别；每个抽取均有两边回归测试。
- [ ] **NET-03｜公共重复实现治理**：对 12 份完全相同单元和其他共享文件先确定唯一规范源与依赖方向；覆盖 `ThreadPool`、`IOCPManager`、`FixedMemoryPool`、`IPAddrFilter`、`WinSock2` 及 `ws2tcpip/wsipx/wsnetbs/wsnwlink.inc`。
  - 验收：使用公共实现后两个网关均能独立构建、连接/收发/断线场景通过；未采用公共化的复制件记录原因。
- [ ] **NET-04｜运行时生命周期审查**：在 [IOCPManager.pas](Source/LoginGate/IOCPManager.pas)、[ClientThread.pas](Source/LoginGate/ClientThread.pas)、[ClientSession.pas](Source/LoginGate/ClientSession.pas)、[SendQueue.pas](Source/LoginGate/SendQueue.pas)、`ThreadPool.pas` 中审查启动/停止、socket 所有权、锁/事件释放、并发关闭、发送队列边界和超时处理；SelGate 对应单元必须单独测试。
  - 验收：高并发连接/断连、服务关闭和队列耗尽下无死锁、UAF、重复释放；尽可能用压力/故障注入复现。
- [ ] **NET-05｜配置和人机界面**：对 LoginGate/SelGate 的 `ConfigManager.pas`、`GeneralConfig.pas`/DFM、`PacketRuleConfig.pas`/DFM、`Misc.pas`、`MemPool.pas` 梳理配置默认值、覆盖次序、校验和 UI 序列化差异。
  - 验收：旧配置仍可读取；非法配置有明确诊断；UI 保存后配置行为稳定。
- [ ] **NET-06｜WinSock 与系统 ABI**：为自定义 `WinSock2.pas` 和 `.inc` 声明核对 Delphi 37 的 `Windows` 类型、记录布局、指针/整数宽度和 API 导入约定，不与 RTL 自带同名单元意外冲突。
  - 验收：Win32/Win64 分开编译，socket API、IOCP 结构大小/偏移与系统定义匹配。

### 4.2 RunGate、旧 LEG 与插件接口

- [ ] **NET-07｜RunGate 入口与发布**：审查 [RunGate.dpr](Source/RunGate/RunGate.dpr)、[RunGate.dproj](Source/RunGate/RunGate.dproj) 的 FastMM 初始化顺序、`MirClientContext.pas`、`RunGatePluginInterface.pas`、`RunGateUtils.pas` 和窗体配置；明确主进程外部依赖。
  - 验收：冷启动、更新、连接/重连、关闭、插件缺失/加载失败等路径有检查记录。
- [ ] **NET-08｜插件 DLL ABI**：检查 [ClientPlug.dpr](Source/RunGate/Demo/ClientPlug/ClientPlug.dpr) 与 [RunGatePlug.dpr](Source/RunGate/Demo/RungatePlug/RunGatePlug.dpr) 及其接口单元；审查导出名、调用约定、字符串编码、结构对齐、DLL 位数和版本协商。
  - 验收：按目标平台构建的插件可由对应宿主载入；失配时明确拒绝而非破坏进程。
- [ ] **NET-09｜旧版 RunGate 工程退场/恢复**：完成 `BLD-05` 决议后，对 legacy 专属逻辑进行与新 RunGate 的行为差异比较；未确认继续使用前不将缺失的 `RunGate_LEG.dpr` 当作有效核心工程。
  - 验收：迁移/弃用说明列明运行部署对象和回滚方法。

## 5. P1：数据库、存档与配置数据兼容

- [ ] **DB-01｜后端映射**：梳理 `DBServer` 的 [RoleDB.pas](Source/DBServer/RoleDB.pas)、`MySqlRoleDB.pas`、`SqliteRoleDB.pas`；`LoginSrv` 的 [AccountDB.pas](Source/LoginSrv/AccountDB.pas)、`MySqlAccountDB.pas`、`SqliteAccountDB.pas`；`GameCenter` 的 `GHeroDB.pas`、`uSqliteDB.pas`、`ParadoxDataSet.pas`；`M2Engine` 的 MySQL/SQLite `*DB.pas` 与 `M2DataCommon.pas`。
  - 验收：逐业务数据域列出后端、表/字段、唯一键、事务边界、NULL/编码语义和数据所有者；确认 MySQL/SQLite 后端关键行为等价或注明差异。
- [ ] **DB-02｜迁移前存档与快照**：为 SQLite/MySQL/Paradox/Access 及项目自有 `.DB/.RES` 数据准备脱敏快照和校验工具。先记录历史输入的行数、主键、关键字段和服务状态，再测试迁移/回滚。
  - 验收：迁移前后记录数量、关键校验和、索引、编码及业务查询结果一致；回滚步骤在副本数据上走通。
- [ ] **DB-03｜Access/Jet 兼容面**：在 [DataManage.pas](Source/M2Engine/DataManage.pas) / `LocalDB.pas` 中盘点 ADO、`TADOConnection/TADOQuery`、`Microsoft.Jet.OLEDB.4.0`、COM 初始化以及实际 `.mdb` 数据用途。确定这是否仍为部署/管理工具的业务契约，核验 Delphi 37 所需 ADO/ACE/Jet 位数和操作系统驱动。
  - 验收：使用生产数据副本实际读写测试；若替换 Jet/ADO，先写兼容性迁移工具并测试恢复，不直接改连接字符串。
- [ ] **DB-04｜连接和资源生命周期**：检查 `DBServer`、`GameCenter`、`LoginSrv`、`M2Engine` 数据库连接的创建/关闭、共享连接多线程使用、事务失败与重试、参数化和异常日志。
  - 验收：故障注入（服务不可达/约束错误/断连）不会丢失部分提交或泄露连接；关键 SQL 行为有测试。
- [ ] **DB-05｜重复数据转换单元**：文件哈希确认 [GameCenter/ParadoxConv.pas](Source/GameCenter/ParadoxConv.pas) 与 [RunGate/ParadoxConv.pas](Source/RunGate/ParadoxConv.pas) 相同，`ParadoxDataSet.pas` 配对文件也完全相同。
  - 验收：统一数据源前验证两工程编译条件/接口相同；抽到共享位置并使两项目指向同一单元，或记录分叉必须保留的理由；导入/导出结果与现有格式一致。
- [ ] **DB-06｜日志与大文件查询**：审查 [LogDataServer.dpr](Source/LogDataServer/LogDataServer.dpr) 对应的 `FileSearchPool.pas`、`ThreadPool.pas`、`uFastFileStream.pas` 和服务窗体/查询设置。
  - 验收：记录查询范围、编码、日志轮转/并发写入、取消和最大内存行为；对大日志及损坏记录有边界测试。

## 6. P1：M2Engine 与业务模块边界

- [ ] **M2-01｜主引擎入口清册**：从 [M2Server.dpr](Source/M2Engine/M2Server.dpr) 与 [M2Server.dproj](Source/M2Engine/M2Server.dproj) 提取全部 `DCCReference`、窗体、条件编译、资源和平台差异，分组为世界/地图对象、玩家/角色、NPC/怪物、物品/技能、插件、存储、网络、UI/GM 管理。
  - 验收：每个进入清单的单元归属唯一业务模块或标明交叉依赖；Win32/Win64 不同搜索路径/符号有对照。
- [ ] **M2-02｜引擎状态与共享全局**：重点审查 `M2Share.pas`、`UsrEngn.pas`、`Envir.pas`、`ObjGame.pas`、`ObjPlayer.pas`、`ObjMon*.pas`、`ObjNpc.pas`、`M2Threads.pas`、`M2Locker.pas` 和 `M2Definition.pas`。
  - 验收：记录世界状态、线程访问权、锁顺序、对象生存期/归属以及停止服务的顺序；先补关键特征测试，再分阶段收窄全局共享状态。
- [ ] **M2-03｜系统 API 和位宽**：在 M2 及 Common 全量查找 `NativeInt/NativeUInt`、`Integer`/指针混用、句柄、record packing、汇编和外部 DLL 导入；审查 `Win32/Win64` 条件分支及结构/回调 ABI。
  - 验收：对 64 位指针、句柄、网络字段和序列化整数的用途有类型审查记录；运行时协议/存档字节布局无非预期变化。
- [ ] **M2-04｜插件和热加载**：梳理 [PluginManager.pas](Source/M2Engine/PluginManager.pas)、`PluginInterface.pas`、`PluginImplement.pas`、`PluginFunc*.inc`、`MemoryModuleEx.pas`、LuaScript 与 `DllRes` 下的 32/64 位 DLL。
  - 验收：插件入口、导出符号、位数、调用约定、签名/加载失败及卸载状态有文档和测试；插件升级有回退方案。
- [ ] **M2-05｜DLL 资源清册**：盘点 `Source/M2Engine/DllRes/` 的 CommonScript、IPLocal、RecvLog、RemoteScript、ScriptDecrypt 的 `.32.dll/.64.dll/.RES/.rc` 成对关系。判断 `.dll` 是待嵌入资源、交付运行文件或历史生成物，追踪每个 DLL 的源代码和许可。
  - 验收：二进制来源/版本/架构/哈希可追踪；Win32/Win64 资源对应正确；重建前后导出/API 或行为匹配。
- [ ] **M2-06｜游戏脚本与脚本兼容性**：整理 `Source/M2Engine/LuaScript`、pLua 源码和服务器脚本的 API/回调；保持既有脚本语义。
  - 验收：为事件参数、返回值、异常/超时、全局状态与 Lua DLL ABI 建立样例；插件升级不静默改变脚本结果。
- [ ] **M2-07｜安全/加密模块**：梳理 `EncryptUnit*`、`EDcode`、RSA/LockBox、`VMProtectSDK`、`WinLicense_Inc`、验证码与协议解密调用，确认是系统安全功能还是遗留适配代码。
  - 验收：不得自行更换算法或密文格式；建立已知输入/输出与版本兼容向量；许可证和生产密钥隔离。
- [ ] **M2-08｜游戏逻辑切片**：分别为路径查找/地图（`PathFind*.pas`）、背包和物品（`ItmUnit.pas`、`GroupItems.pas`、`ItemRules.pas`、`ItemEffects.pas`）、魔法/伤害（`Magic.pas`、`MagicIntervalUtils.pas`、`StruckDamageAbsorbUtils.pas`）、NPC 命令（`HandleNpcCmds.pas`、`Npc*Cmd.pas`）制定小范围改造条目。
  - 验收：每个逻辑切片有确定输入/输出和业务负责人复核；随机/边界事件有固定回归用例。

## 7. P2：公共单元、重复代码与源文件可维护性

- [ ] **COM-01｜公共 API 盘点**：对 `Source/Common/` 中 `Common.pas`、`Grobal2.pas`、`HUtil32.pas`、`SDK.pas`、`EDcode.pas`、`EncryptUnit*.pas`、`Hash*`、`Unit*`、`Memory*` 等公共源单元，生成引用工程/引用单元图。不要仅因文件放在 Common 就视为所有应用安全可用。
  - 验收：核心 Common 单元有公开接口、依赖层和使用者清单；循环依赖和跨层依赖按实际调用逐条处理。
- [ ] **COM-02｜跨模块相同实现**：已通过内容哈希验证一些完全相同文件：`Client-HGE/AsyncCalls.pas`、`M2Engine/AsyncCalls.pas`、`RunGate/AsyncCalls.pas` 三份相同；`Client-HGE/WinSock2.pas`、`LoginGate/WinSock2.pas`、`SelGate/WinSock2.pas` 三份相同；`GameCenter` 与 `RunGate` 的 `ParadoxConv.pas`/`ParadoxDataSet.pas` 相同；`LoginGate` 与 `SelGate` 含多份相同 IOCP/线程/同步单元。
  - 验收：对每组建立“直接复用/生成式拷贝/有意独立”的决策；抽取时保持 Delphi unit 名、编译定义、条件编译和所有既有工程路径兼容。
- [ ] **COM-03｜同名实现不等于同一职责**：检查 LoginGate/SelGate `Protocol.pas`、`ClientSession.pas`、`ConfigManager.pas` 等差异文件，以及 `LoginGate/EDcode.pas`、`RunGate/EDcode.pas`、`Common/EDcode.pas` 等不同实现；不可仅按文件名机械合并。
  - 验收：每个被合并单元有行为差异对照和调用者检查；安全/协议代码有人工复核。
- [ ] **COM-04｜历史副本目录**：检查 `Source/Common/RSA/相关资源/RSA2048` 与 `Source/Common/RSA` 中多个内容相同的 LockBox 单元，以及重复 FastMM/第三方示例；保留来源和许可信息。
  - 验收：明确哪份用于生产、哪份仅为历史参考；不从项目搜索路径误载入样例版本。
- [ ] **COM-05｜编码、条件编译与行尾**：为含中文界面/资源文本的 `.pas/.dfm/.rc/.inc` 记录实际编码；检查 `{$IFDEF}`、资源指令和老版本兼容定义。修订单元时限于所需文件变更。
  - 验收：差异审查无整文件编码/换行噪声；窗体、资源、中文配置在 Delphi 37.0 保存/重开后内容一致。
- [ ] **COM-06｜异常和诊断约定**：为公共文件/配置解析/插件加载/数据库连接/网络初始化定义日志必需字段（子系统、错误码、资源 ID/请求 ID、上下文、敏感字段遮蔽）。
  - 验收：故障可在测试环境定位；不记录密码、令牌、真实账号或密钥。
- [ ] **COM-07｜第三方源码边界**：标记被复制/修改的第三方 `.pas/.inc` 与本项目业务单元，升级时保留本地 patch 记录和许可证。
  - 验收：供应商目录未被静默大规模重格式化；每个本地改动可追溯至补丁/变更记录。

## 8. P2：测试、验证和上线流程

- [ ] **TST-01｜测试环境与合成数据**：准备隔离的 Delphi 37.0 构建机器/VM、测试库、模拟服务端点和合成游戏数据；确认所有写入都不会触及生产库/生产目录。
  - 验收：开发者可按步骤重建环境；无生产密码或真实玩家数据保存在提交/日志/样例中。
- [ ] **TST-02｜公共逻辑单测**：优先覆盖哈希/编码转换、协议编解码、路径计算、配置解析、SQLite/MySQL 数据层适配及Paradox 导入导出中可隔离部分。
  - 验收：单测可用 RAD Studio 37.0 工具链重复运行；失败包含最小可复现输入。
- [ ] **TST-03｜金样本和特征测试**：在现有测试缺失时，为登录握手、网关转发、角色选择、关键存档和 Lua 回调建立能固定旧行为的样例。
  - 验收：迁移/重构前后输出或协议字节在允许兼容范围内；有意行为变化必须更新基准并留审批/说明。
- [ ] **TST-04｜核心服务联调**：覆盖 `LoginSrv → LoginGate → SelGate → RunGate → M2Server` 的会话链路，并将 DBServer/GameCenter/LogDataServer 按实际部署关系纳入；从配置启动、正常关闭、异常断线、重启恢复到日志检查全过程。
  - 验收：每个核心环境有步骤、输入数据、预期/实际结果和版本标识；缺失模拟依赖明示阻塞。
- [ ] **TST-05｜Win32/Win64 ABI**：只对已确认支持的工程构建目标矩阵；测试 DLL 加载、协议/文件读写和与数据库驱动的架构匹配。
  - 验收：无目标间 DCU/BPL/OBJ 混用；发布的 native DLL 位数和依赖能通过工具核验。
- [ ] **TST-06｜回滚与数据恢复演练**：在副本环境演练数据快照、服务停止/升级/回滚，验证程序版本与 DB schema/文件格式匹配。
  - 验收：恢复不依赖只读的旧生产环境；版本回退后业务数据可读，流程有日志与时长记录。
- [ ] **TST-07｜CI/自动化程度**：先证明本机/VM MSBuild 与编译器组件目录配置可重复，再按许可和环境限制决定是否上 CI。CI 不存放 IDE 许可凭据或用户级私密组件。
  - 验收：自动构建步骤和本机命令一致；无法自动化部分列出原因及人工验收替代。

## 9. P3：代码结构整理（必须在相应基线后）

- [ ] **CLN-01｜配置读取统一**：在确认 Client、网关、服务端的配置优先级和默认值后，逐个配置项移出硬编码；为缺项/非法值提供安全默认和诊断。
- [ ] **CLN-02｜共享线程/同步工具统一**：仅在 `NET-03/04` 的接口、线程模型验证后收敛重复实现，避免并发策略改变和单元名冲突。
- [ ] **CLN-03｜数据库层边界**：仅在 `DB-01–05` 确认数据等价后，封装 MySQL/SQLite/Jet 的差异；业务层不直连厂商特有对象，迁移和生产 schema 分开版本化。
- [ ] **CLN-04｜大型引擎切片**：以功能边界逐个缩小 M2 大单元/共享变量；不为了形式化“分层”新增无法单测或影响调用约定的间接层。
- [ ] **CLN-05｜命名/注释/格式**：按修改点局部统一；第三方原始代码保持可比较，先明确编码再调整中文标识或资源文本。
- [ ] **CLN-06｜依赖/旧样例退场**：对未引用旧 DLL/DEMOs/历史 Delphi 包，只在有全仓搜索、DFM/脚本/部署验证、许可证审查和源码仓库留存策略后单独移除。

## 10. 分模块推进与阶段退出门槛

| 次序 | 模块 | 开始条件 | 本模块退出门槛 |
|---|---|---|---|
| 1 | Delphi 37.0 工具链和依赖清册 | `BLD-01–12` 的范围/阻塞已登记 | 清洁 Debug/Release 至少有可重复的首轮构建记录；未通项已分类 |
| 2 | Common 与共享存储/网络单元 | 已确认被两个以上核心入口使用的接口、独立行为基线 | 单元可在使用者工程中独立编译；所有直接调用点通过回归；无未记录 API/协议变化 |
| 3 | LoginGate / SelGate 登录与选角链路 | `NET-01/02` 协议/差异表和金样本就绪 | 两侧独立构建；旧协议样例和异常关闭测试通过 |
| 4 | LoginSrv / DBServer 登录与角色数据 | `DB-01/02` 数据快照及后端矩阵就绪 | 登录/角色读写、错误事务和备份/恢复样例通过 |
| 5 | RunGate 及插件 | `NET-07–09` 决定 LEG 与插件兼容策略 | 宿主、插件分别构建；对应 ABI 加载/故障处理及客户端连接测试通过 |
| 6 | GameCenter / LogDataServer | `DB-02/04/06` 数据和日志检查就绪 | 服务联调、Paradox 导入/导出、日志查询/轮转通过 |
| 7 | M2Engine | `M2-01–07` 依赖、平台及高风险行为基线完成 | 声明支持平台可以构建；插件、脚本、存档、关键游戏逻辑有回归证据 |
| 8 | Client-HGE | Client 缺失组件来源/范围决议、UI/资源与协议样例就绪 | 使用的图形/音频/编解码/系统 DLL 齐全；资源和登录/通信流程经过桌面端验证 |
| 9 | 清理与发布 | 范围内应用和依赖均有状态/许可记录 | 新环境构建、测试、升级/回滚、配置和部署说明完整 |

## 11. 每轮结束规则与变更关闭模板

**每完成一轮，必须单独验收并立即形成一个独立 Git 提交，提交成功后再开始下一轮。**一轮原则上只对应一个清单任务 ID；仅当多个子项不能拆开验证且共同实现同一结果时才允许合并。提交前确认工作区差异只包含本轮内容，并运行 `git diff --check`。完成条件、失败结果和未运行的测试均如实记录；构建/测试因环境阻塞时，状态应为 `阻塞` 而不是完成。

每轮在 PR/提交说明或台账中填写：

```text
清单 ID：
README 当前状态更新：
修改工程/文件：
RAD Studio / dcc 版本：
Platform / Config：
构建命令及结果：
测试/人工验收证据：
兼容性（协议、数据库、插件、配置）：
未覆盖范围/风险：
回滚方式：
本轮 Git 提交哈希：
GitHub 推送状态/远端哈希（如要求推送）：
```

## 12. 本次静态盘点确认、但尚未完成修复的事项

1. `RunGate_LEG.dproj` 的主源码文件缺失；Client-HGE 工程引用的 HGE/DSPack/qrencode 目录缺失于当前仓库。
2. `Client.dproj` 有开发机 Debug 输出路径；`M2Server.dproj` 有 UPX 可执行绝对路径和 D:/H: 部署路径；`GuiEdit.dproj` 有 `D:\Source\...` 旧路径。
3. `M2Server.dproj` 声明 Win32/Win64，并在两个构建平台配置不同第三方搜索路径/打包步骤；它引用的旧 package ID 尚未在 Delphi 37.0 验证。
4. 服务工程的 `AnyCPU`/`DCC32`/旧 `Version=7.0` 是工程文件里记录的历史设置，不能据此宣称 Delphi 37.0 可构建或确定它们实际编译器版本。
5. `DataManage.pas` 明确使用 ADO/Jet Provider `Microsoft.Jet.OLEDB.4.0`；需作为数据库兼容性专项验证，而不是直接替换。
6. 目录/文件哈希能确认存在重复和分叉，但不代表其行为可互换。清单仅规定先对照、建样例、后决定共享或迁移。
7. 当前核验为静态文件/配置盘点；没有把整仓库或任一核心工程报告为已成功在 RAD Studio 37.0 构建。
