# 维护 Linear 软考展示页

这个仓库只存放产品介绍和展示素材。可以直接在线[编辑 README](https://github.com/Winston-Tao/linear-ruankao/edit/main/README.md)，在 Preview 中检查排版后提交。

## 网站每次上线后

1. 先确认[网站版本](https://mentorai.top/release.json)与本次已验收的版本一致。保留 README 里 `linear:status` 的起止注释，发版工具只在这两行之间更新正式题量和版本。其余文字、图片与链接可自由编辑。
2. 按[公开目录](https://mentorai.top/chapters/)核对章节与案例，按[计算专项](https://mentorai.top/calculation)核对模型和练习范围。检查练习入口是否仍可直接打开，确认访客和登录用户各自能做什么。
3. 有考生能直接使用的新功能时，先改相关介绍或操作示例，再把一句话写入「最近更新」，保留最近三条。内部维护仅核对状态和入口。撤回功能或回退版本时也要移除失效说明。
4. 预览桌面与窄屏布局。用无登录信息的浏览器核对每日练习、章节、试算和反馈入口，确认横幅与实拍图显示正常。必要时同步修改仓库 About。

## 更新图片

| 文件 | 内容 |
| --- | --- |
| `assets/linear-ruankao.png` | 可点击的品牌横幅，指向每日练习 |
| `assets/pipeline.png` | 流水线的参数输入和示例结果 |
| `assets/linear-programming.png` | 深色模式下的可行域、顶点与目标值 |
| `assets/chapter-practice.png` | 章节小节列表 |
| `assets/case-practice.png` | 交卷前的漏答提示 |

使用全新的访客环境和演示输入，只展示公开操作界面。不要上传个人信息、真实学习记录、受保护的题目正文或答案、站点源码、配置和内部记录。调整图片时一并检查替代文字和链接。
