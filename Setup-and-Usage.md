# 安装与使用

## 运行本地控制台

1. 准备 Node.js 20+ 和 Python 3。
2. 在项目目录建立 Python 虚拟环境并安装依赖：

   ```sh
   python3 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   ```

3. 启动服务：

   ```sh
   node dashboard.mjs .venv/bin/python 8830
   ```

4. 在浏览器打开 <http://127.0.0.1:8830/>。如需改端口，把最后一个参数换成可用端口，例如 `8831`。

macOS 上直接运行会启用 `macos-native` 控制模式。首次使用，请在「系统设置 → 隐私与安全性」允许当前终端/应用的**屏幕录制**和**辅助功能**权限，然后重新检测微信窗口。

## 微信窗口控制

- 打开微信小游戏后，在控制台先选「检测微信窗口」。状态检查会解释窗口或权限是否缺失。
- 「读取微信」只读取并分析当前游戏窗口，不会点击棋盘。
- 「开始自动出牌」会先等待手动切回微信；若 1.5 秒内没有切回，控制台会尝试激活并置顶目标窗口。启动后仍可随时暂停。
- 运行期间切到其他应用、目标窗口变化或点击坐标越界时会触发保护并暂停。遇到状态异常时先暂停，再重新读取当前盘面。
- 截图尺寸可为标准分辨率、Retina 或缩放窗口；如果识别不合理，先核实窗口和画面完整性，不要根据预测分数盲目自动点击。

## 离线复盘

在控制台使用「导入截图」选择本机截图。也可在启动时预载一张截图：

```sh
node dashboard.mjs .venv/bin/python 8830 /path/to/board.png
```

离线模式适合观察识别结果和候选走法，不连接微信窗口。实拍截图、录像和图鉴缓存应保存在本机；本仓库不会附带你的实际对局数据。

## 自博弈训练与评测

控制台下方有训练/评测面板。命令行示例：

```sh
# 5 类关卡的对照评测
.venv/bin/python train_rl.py --arena --episodes 80

# 高难可解局与随机洗牌局压力评测
.venv/bin/python train_rl.py --stress --episodes 40 --json

# 增量训练；默认热启动现有权重，仅更优时晋级
.venv/bin/python train_rl.py --iterations 4 --episodes 48 --json
```

`--fresh` 可从零训练，`--out custom_weights.npz` 可把新权重写入其他路径。模拟评测不等于真实微信对局胜率。

## 测试

```sh
.venv/bin/python -m unittest -v
node --test test-macos-control.mjs
TILE_PYTHON=.venv/bin/python node --test test-autoplay.mjs test-flight-recorder.mjs
.venv/bin/python replay_arena.py
```

部分实拍用例会查找仓库父目录中的样本；额外样本可通过 `TILE_EXTRA_FIXTURE_DIR` 指定。
