# 共享动效物理、3D 运镜与旁白友好型声效规范（v0.2）

> 电影感不是靠堆特效，而是靠**「3D 镜头呼吸调度 + 精准物理缓动 + 旁白友好型四层实录声效」**三者严丝合缝咬合。

---

## 一、 经典 8.5 秒电影级 4 拍叙事节拍（4-Beat Cinema Arc）

适用于柱状图、饼图/环图、折线图等所有高能数据镜头（总时长 `8.5s`，30fps / 60fps）：

| 拍子 | 时间窗 | 3D 镜头调度 | 画面焦点与文字克制 |
| :--- | :--- | :--- | :--- |
| **Beat 1 沉浸开场** | `0.0s – 1.2s` | 低角度广角摇臂潜入 / 凌空俯冲，建立深空黑曜石舞台景深 | **前 4.5–5 秒严禁出现大标题！** 让纯 3D 光影材质第一时间钩住观众眼球 |
| **Beat 2 节奏推进** | `1.0s – 4.4s` | 跟随数据主体横向漫游 / 环绕展示 / 贴线穿梭飞行 | 数据依次生长/落位/穿行；每个真实节点亮起直接标注，零冗余框线与图例 |
| **Beat 3 高潮定音** | `4.4s – 5.6s` | 摇臂大拉远或聚焦微推，全景锁定最终冠军/拐点 | 唯一主角触发能量冲击光环 + 暖色体积顶光点亮 + 镜面地板同步反光 |
| **Beat 4 电影终态** | `5.4s – 8.5s` | 极克制微漂移/呼吸收尾 | 左上角极简片名式标题柔滑浮现（≤ 1 行小眉标 + 1 行大结论），能量微光流动，留足 2.5s+ 给旁白收束 |

### 缓动曲线硬规矩
- **生长 / 落位 / 滑出**：`expo.out` 或 `power3.out`（爆发有力，落点如磁吸刹车；**严禁 `linear` 或廉价 `bounce.out`**）。
- **相机摇臂衔接**：`smoothstep` 或分段 `easeInOutCubic` 插值（严禁突变切镜或加速度尖刺）。

---

## 二、 双通道确定性渲染合约（Three.js + HTML/SVG + HyperFrames）

为确保 `hyperframes render` 多进程并行渲染 100% 帧同步、不丢帧、不闪烁：

1. **单一真相函数 `renderAt(time)`**：
   - 把 Three.js 场景更新（几何体进度、材质发光、相机位姿、冲击波、粒子）与 HTML 标注的 `vector.project(camera)` 2D 投影全部收敛在同一个纯函数 `renderAt(t)` 中。
2. **双事件绑定**：
   - 监听 `window.addEventListener("hf-seek", (e) => renderAt(e.detail.time))`。
   - 同时注册一个暂停的 GSAP 代理时间轴 `window.__timelines["<composition-id>"] = tl`（通过 `tl.to(proxy, { t: DURATION, duration: DURATION, ease: "none", onUpdate: () => renderAt(proxy.t) }, 0)` 驱动）。
3. **零随机性污染**：
   - 严禁在 `renderAt(t)` 内使用 `Date.now()`、`performance.now()` 或裸 `Math.random()`；漂浮光斑/粒子必须用确定性伪随机种子（如 Mulberry32）预先初始化，再用 `Math.sin(t * freq + phase)` 计算位置。
4. **Three.js UV 贴图防反坑**：
   - `CanvasTexture` 默认 `flipY = true`，为自定义柱体/几何体写入渐变 UV 时，必须按 **`uv.y = clamp(y, 0, 1)`** 映射（顶部 1、底部 0），切勿写成 `1 - y` 导致亮暗上下颠倒。

---

## 三、 四层「旁白友好型」电影声效规范（VO-Safe Cinema Audio）

> **核心痛点**：图表视频最终会剪进口播旁白里！普通算法合成正弦波听起来廉价，而纯预告片级重爆点又会直接盖掉人声。因此 v0.2 强制采用**实录素材 + 4 总线混音 + 人声频段挖空**。

### 4 条声效总线架构（HyperFrames `<hf-audio-group>` + `data-fx-chain`）
1. **Bus 1 · `bed`（深空氛围底盘）**：实录科幻深空 Drone + `chorus` 展宽声场 + `lowpass 1000 Hz` 暗调滤镜 + `reverb` 大厅空间，全程低电平铺底并在高潮瞬间自动退让。
2. **Bus 2 · `motion`（运镜风声与推升）**：实录 `whoosh-cinematic` / `whoosh` / `riser` + `highpass 95 Hz` + `saturate(tanh)` + `reverb`；`riser` 必须在高潮前 `0.05s` 骤然切断，制造电影级“爆前呼吸”。
3. **Bus 3 · `nodes`（精密水晶微触）**：实录 `click-soft` / `ping` / `chime` + `highpass 280 Hz` + `peaking 3.6 kHz -2.5 dB`（去刺耳）+ `delay 185ms` + `reverb`。
4. **Bus 4 · `climax`（旁白友好型克制落点）**：实录 `trailer-braam`（加 `lowpass 900 Hz` 柔滑滤顶）+ `impact-bass-1`（加 `lowpass 110 Hz` 纯超低频轻触）+ `sparkle` 高频微闪；总线强制加 **`peaking 1200 Hz, -6.5 dB`** 避让人声中频，且 1 秒内迅速淡出，**绝不拖一堵低音墙压过解说金句**。

### Master 母带总线红线（`#root` `data-fx-chain`）
- **必加人声口袋挖空**：`peaking 1400 Hz, -5.5 dB, Q 0.75` + `peaking 320 Hz, -3.0 dB`（给 `-14 LUFS` 口播人声留出丝绒般的清晰空间）。
- **真峰值限幅器**：`truepeak ceiling: -6.0 dBTP`（保证旁白叠加时零削波、无需手动再拉低轨）。
- **响度验收标准**：整体集成响度 **`-21` 至 `-24 LUFS`**，高潮 0.5s RMS 峰值 **`-18` 至 `-21 dB`**，声场宽度（S/M）≥ `0.50`。
- **HyperFrames 自动化铁律**：一旦给 `<audio>` 写了 `volume` 自动化轨道（`data-automation`），轨道里的 `v` 是 **0..1 绝对电平**并会覆盖 `data-volume`，调电平必须直接改 `points[].v`！
