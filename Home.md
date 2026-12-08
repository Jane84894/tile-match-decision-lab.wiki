# 叠牌决策台

本项目是一个运行在本机的《羊了个羊：星球》观察、复盘与决策工具：识别本地截图中的牌面，比较候选走法，回放对局，并可连接 macOS 上的微信小游戏窗口执行自动出牌。它还包含纯 NumPy 自博弈训练与 3D 关卡评测。

> **结果说明：** 自动搜索和模型评分用于比较候选，不保证清盘。识别不确定的遮挡牌会影响推演；请以游戏画面和卡槽核对为准。自动控制时始终保留暂停能力。

## 从这里开始

- [安装、启动与使用](Setup-and-Usage) — macOS 原生控制、截图复盘、自博弈训练和测试
- [故障排查](Troubleshooting) — 端口、权限、截图识别与暂停问题
- [源代码与算法审计](https://github.com/Jane84894/tile-match-decision-lab)

## 快速启动（macOS）

需要 Node.js 20+ 和 Python 3。解压项目后，在项目目录运行：

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
node dashboard.mjs .venv/bin/python 8830
```

然后访问 <http://127.0.0.1:8830/>。首次启用微信窗口控制时，需要为运行控制台的终端或应用授权 macOS「屏幕录制」与「辅助功能」。

非 macOS 环境可以使用离线截图复盘与训练/评测功能；不提供本机微信窗口的原生控制。
