<img width="100%" alt="Tongseoi Machine" src="https://github.com/user-attachments/assets/92a744f1-5072-4e0b-a93e-0fa8c1358c4b" />

# 🍬 Tongseoi Machine（糖水机）

<p>
  <a href="https://github.com/Slevin-Wong/Tongseoi-Machine/stargazers"><img src="https://img.shields.io/github/stars/Slevin-Wong/Tongseoi-Machine?style=flat&color=e6a23c" alt="GitHub stars" /></a>
  <img src="https://img.shields.io/badge/Version-v3.2-2563eb?style=flat" alt="Version v3.2" />
  <a href="https://pan.quark.cn/s/491f6715752d"><img src="https://img.shields.io/badge/%E6%8F%90%E7%A4%BA%E8%AF%8D%E7%94%BB%E5%86%8C-%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0-f43f5e?style=flat" alt="提示词画册" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/Slevin-Wong/Tongseoi-Machine?style=flat&color=10b981" alt="License" /></a>
</p>

> 把人从画面里抽走，背后依然应该是一个正常运作的世界。

平时直接让 AI 写人像生图提示词，很容易写出一些假假的、像影楼或棚拍摆拍出来的东西。原因很简单：模型默认只盯着中间那张脸堆砌“绝美、8K、电影感”，却没给背景留一点真实生活的痕迹。

**Tongseoi Machine** 是我这两年生图时，对着各种翻车情况一条条攒下来的写实人像提示词 Skill。它的做法反过来：先想好这是一个什么故事、这一帧画面里该有哪些日常细节，想好了这些之后，再把主角放进去。

---

## 先看效果与提示词画册

如果你不想先看说明，可以直接翻我整理的交互式提示词画册（持续更新）。里面每张实测成图都配着我实际跑出来的完整提示词，拿去直接用、直接验证这套规则的效果就行：

- 糖水机提示词画册：https://pan.quark.cn/s/491f6715752d

---

## 怎么用

把仓库里的 `Tongseoi Machine.md` 丢进你常用的网页版大模型或本地 Agent 工具里，启动后能看到自带的用法引导。

丢一个模糊的想法进去（哪怕只有几个字），它会带你走三步：

1. **发散方向**：先帮你摸清这个想法能拆出几个不重复的主题方向，并定好每组数量，窄题材绝不硬凑注水。
2. **罗列元素**：按分组用结构化的方式列出每条创意里的场景、光线、人物状态和穿搭要素，方便你直接挑编号。
3. **扩写成稿**：回复你挑中的编号，它会把选中项扩写成带完整环境层次和拍摄参数的生图提示词。

赶时间的话，直接说一句“跳过策划直接出创意”或者“直接出详细脚本”也可以。

<img width="730" height="957" alt="image" src="https://github.com/user-attachments/assets/cf6e68dc-f6ca-40bf-b66d-7418167ade20" />


---

## 规则里重点管了哪几件事

- **先写世界，再放人**：不靠堆“8K、大师光影”凑画质，而是把光源来处、日常物件和正在发生的动作写实，去掉纯色背景和摆拍感。
- **管住容易跑偏的词**：把“俯视”“背对镜头”这类抽象机位翻译成相机真正拍得到的画面细节，同时从源头拦掉容易把写实图带偏成动漫或 3D 建模的词。
- **个人偏好可随时覆盖**：默认的人物风格和穿搭习惯（比如我个人不喜欢丝袜）都只是我自己的默认设定，不合口味的话，对话里直接说一句让它改就行，整轮会话都会记住。

---

## 仓库里的两个文件

- `Tongseoi Machine.md`：主文件，只导入这一个就能完整运行。
- `Tongseoi Machine.reference.outfits.md`：附带的 1,407 套穿搭拆解参照库。平时**不需要加载**，需要细化穿搭时按需查几行就行，不占上下文。

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=Slevin-Wong/Tongseoi-Machine&type=Date)](https://star-history.com/#Slevin-Wong/Tongseoi-Machine&Date)

## License

[MIT](LICENSE)
