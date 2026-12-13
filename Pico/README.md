# PinchDrop for PICO Space Pro

PinchDrop 的 PICO Space Pro（PICO 4 Ultra / Space Pro）原生适配。基于上游 [xibihe/PinchDrop](https://github.com/xibihe/PinchDrop) 的场景资源与展开参数，保留原版观感：模型不做归一化，使用原始相机坐标（RDF：+X 右、+Y 下、+Z 前），统一 0.86 倍缩放、展开在头前 0.36 米，观察者站在拍摄机位稍后向场景内观看。

构建时把上游的 `.sog` / `.splat` 场景转换为高斯 PLY，头显在本地加载模型，手机只负责显示配对照片。

## 场景

使用上游的 4 个场景：北京·银杏、塞里雅兰瀑布、伊尔库茨克·粉色雪夜、伊尔库茨克·湖畔。

## 构建

在 `Pico/` 目录下：

- 依赖：JDK 17+、Android SDK Platform 35、Build Tools 35.0.1、Python 3（含 numpy、opencv-python）。
- `./gradlew.bat assembleDebug testDebugUnitTest`（macOS/Linux 用 `./gradlew`）。可用 `PINCHDROP_PYTHON` 指定 Python。
- 产物：`app/build/outputs/apk/debug/app-debug.apk`。

`prepare_assets.py` 读取 `../Vision/App/SceneAssets` 与 `../Phone`，生成到 `build/generated/galleryAssets`，gradle 的 `preBuild` 会自动调用。

## 安装与试玩

1. 头显开启开发者模式和 USB 调试，`adb devices -l` 确认连接后 `adb install -r app-debug.apk`，在应用列表打开 **PinchDrop**。
2. 菜单里用「上一景 / 下一景」选择内置场景，点「预览释放」即可直接展开——不需要手机、不需要相机识别、不需要捏取手势。
3. 也可以玩原版玩法：手机打开 [配对相册](../Phone/index.html) 中的原图并完整显示，授予相机与手部追踪权限，看向照片用右手捏取，粒子汇入掌心后张手展开。
4. 展开后可在场景里走动观看。**长捏约 1 秒可把菜单召回眼前**（走动后菜单留在原地时使用）；看菜单捏住可拖动菜单。
5. 「重置」回到待机；菜单里另有放大/缩小/升高/降低微调按钮。

## 观感说明

高斯泼溅场景在原拍摄机位附近观感最佳。绕到场景侧面会看到薄片/漏斗状结构，这是单图高斯重建的固有限制，上游版本同样存在。建议从展开时的入口方向观看与走近。

## 使用条款

原作及第三方素材的授权说明见[使用条款](../README.md#使用条款)（PolyForm Noncommercial 1.0.0，仅限非商业体验）。
