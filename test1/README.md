# Codex Test Games

一个使用 Python 和 HTML 编写的小游戏项目。

## 项目内容

- `game_launcher.py`：Python 游戏启动器，可以打开贪吃蛇和俄罗斯方块。
- `snake_game.py`：Python `tkinter` 版贪吃蛇。
- `tetris_game.py`：Python `tkinter` 版俄罗斯方块。
- `snake.html`：HTML / CSS / JavaScript 单文件版贪吃蛇，可直接用浏览器打开。

## 运行 Python 游戏

项目只使用 Python 标准库，不需要安装额外依赖。

```bash
python3 game_launcher.py
```

也可以单独运行某个游戏：

```bash
python3 snake_game.py
python3 tetris_game.py
```

## 运行 HTML 贪吃蛇

直接用浏览器打开 `snake.html` 即可。

也可以在项目目录启动本地服务器：

```bash
python3 -m http.server 8765
```

然后访问：

```text
http://127.0.0.1:8765/snake.html
```

## 操作说明

### 贪吃蛇

- 方向键 / WASD：移动
- P / 空格：暂停或继续
- R：重新开始

### 俄罗斯方块

- 左右方向键 / A、D：左右移动
- 下方向键 / S：软降
- 空格：硬降
- 上方向键 / W / X：旋转
- Z：反向旋转
- P：暂停或继续
- R：重新开始
- Esc：关闭窗口

## 说明

Python 版本基于 `tkinter`，适合在本地桌面环境运行。HTML 版本为单文件实现，适合直接在浏览器中体验。
