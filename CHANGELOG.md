
# ethereal  

## Awesome GPT · 下载与更新 / Download & Updates  
## 简体中文

[下载插件](https://gitee.com/MuiseDestiny/plugins/raw/master/zotero-gpt.xpi) · [使用文档](https://plugins.muisedestiny.xyz/docs/gpt)

下载  文件，在 Zotero「工具 → 插件」中点击右上角齿轮，选择「从文件安装插件」。

安装后，在 Zotero「设置 → GPT Pro」右上角可**检查更新**。

使用方法见文档，其中 **Pro 功能**需[购买](https://plugins.muisedestiny.xyz/)并[激活](https://plugins.muisedestiny.xyz/guide)。

请使用上方下载链接；Source code 压缩包不是插件安装包。

---

## English

[Download](https://gitee.com/MuiseDestiny/plugins/raw/master/zotero-gpt.xpi) · [Documentation](https://plugins.muisedestiny.xyz/docs/gpt)

Download the  file. In Zotero, open Tools → Plugins, click the gear icon in the upper-right corner, and choose Install Plugin From File.

After installation, **check for updates** in the upper-right corner of Zotero Settings → GPT Pro.

See the documentation for usage. **Pro features** require [purchase](https://plugins.muisedestiny.xyz/) and [activation](https://plugins.muisedestiny.xyz/guide).

Use the download link above; Source code archives are not plugin installers.




  
# 3.1.4  

## 3.1.4: AI标注  
<img width=1279 height=794 alt=image src=https://github.com/user-attachments/assets/236bd418-d2f9-43cc-a5c8-3ef71e0582be />




  
# 2.2.3  

## 2.2.3  




  
# 2.0.2  

## 2.0.2: AI大纲  
视频介绍：https://www.bilibili.com/video/BV1AkKDzEEPb

![封面](https://github.com/user-attachments/assets/fd10b4d0-e769-4fb7-afba-d6fa9f217724)




  
# 1.8.8  

## 1.8.8  




  
# 1.7.4  

## 1.7.4  




  
# 1.5.2  

## 1.5.2: Tag menu  
- 修复Markdown渲染错误，比如当使用---时，前面全部成为标题等
- 为标签添加右键菜单，方便删除/重置/**分享**标签

<img width=770 alt=image src=https://github.com/user-attachments/assets/afe20c9f-e7fa-4549-a320-2ffa9c89db0b>




  
# 1.4.2  

## 1.4.2: 修复AskPDF报错  




  
# 1.4.0  

## 1.4.0  
* AskPDF 创建向量会存在很多噪声，现将短段落合并，以传达更多有效信息给GPT



  
# 1.3.8  

## 1.3.8  
* 修复某些命令标签报错

以下为命令标签匹配代码的逻辑
j(?:ava)?s(?:cript)?
([\s\S]+?)




  
# 1.3.3  

## 1.3.3  




  
# 1.2.3  

## 1.2.3  
- 重构设置界面，更容易理解

![image](https://github.com/user-attachments/assets/82f99d42-fad4-4a0a-b942-e44b8c967f39)




  
# 1.2.0  

## 1.2.0  




  
# 0.6.0  

## 适配最新beta  
* 修复标签空白



  
# 0.5.0  

## 0.5.0  
建议所有Zotero 7用户升级



  
# 0.3.2  

## 0.3.2: 修复按钮  




  
# 0.3.1  

## 0.3.1  
* 插件名称更改
* 修复命令标签内部代码执行错误
* 更新内置工具箱




  
# 0.3.0  

## 0.3.0: 适配 Zotero 7  




  
# 0.2.9  

## 0.2.9: 加入快捷按钮，文本复制  
但是可以关闭（默认开启）：
**重启Zotero生效**

![image](https://github.com/MuiseDestiny/zotero-gpt/assets/51939531/5536e5d1-0b96-4811-bab3-24fb19b98dba)

![image](https://github.com/MuiseDestiny/zotero-gpt/assets/51939531/fb2cf6bd-3b4d-434c-82d3-df7475781d9b)

![image](https://github.com/MuiseDestiny/zotero-gpt/assets/51939531/a47321ff-173e-4aab-abf8-c6b8070bd7aa)

![image](https://github.com/MuiseDestiny/zotero-gpt/assets/51939531/d0fa00d9-e3fc-424b-86dd-34fc6936e673)





  
# 0.2.8  

## 0.2.8: 修复Mac快捷键，加入历史对话查看  
* 修复Mac唤醒失败
* ↑↓导航历史问题和回答





  
# 0.2.7  

## 0.2.7: 优化读取完整PDF，快捷键变更至Ctrl + /  
* 修复读取PDF遇到正文reference关键词截断问题
*  在输入  会唤醒GPT，因此改用 



  
# 0.2.6  

## 0.2.6: 确保复制成功  
* 修复复制失败的BUG
*  都可唤醒




  
# 0.2.5  

## 0.2.5  
* 命令提示
* 增加chatNumber、relatedNumber命令，前者设置历史对话数量，后者设置AskPDF依据数量
* 网络请求超时报错提醒
* 新增trigger参数，当你输入包含关键词自动触发对应标签
* 命令标签内部代码支持  包裹
* 标签分为：内置标签+用户自定义标签。内置不可删除只可修改，比如修改颜色触发词等。
* 标签关键词触发动画
* 友好化提示
* 修复构建向量不从本地读取Bug

**trigger根据你的提问喜好设置修改， 保存支持，正则表达式**

**一个充满惊喜，精心设计的版本**

**GPT Meet Better Notes**

![image](https://user-images.githubusercontent.com/51939531/233056657-729b5a26-4968-4658-b69e-34ddb296e583.png)

![image](https://user-images.githubusercontent.com/51939531/233057083-7a1aa617-40fe-4d1f-b62e-39b07640349e.png)

空行空格唤醒

![image](https://user-images.githubusercontent.com/51939531/233318152-b9aa695f-bf24-4bed-a179-f4b36922a681.png)





  
# 0.2.4  

## 0.2.4  




  
# 0.2.3  

## 0.2.3: 错误提示，修复PDF解析失败，增加/report命令  
* 友好化错误提示
* 大幅度优化修复pdf解析失败
* 增加  命令方便反馈错误
* 增加  将key快速重置为默认，比如清除 
* 去除 Zotero 启动弹窗



![image](https://user-images.githubusercontent.com/51939531/232471978-58c45c69-62f9-4ade-a71b-c6ad19bfaeb4.png)

![image](https://user-images.githubusercontent.com/51939531/232472835-5bfad24d-542e-4cd7-bb89-6c32404f2581.png)





  
# 0.2.2  

## 0.2.2: 修复部分公式渲染异常  




  
# 0.2.1  

## 0.2.1: 实时渲染MD，增加embeddings错误提示  
* 实时渲染MD
* 增加embeddings错误提示，#84
* 滚动条自动滚动到新增加行
* 增加免费API

https://user-images.githubusercontent.com/51939531/232282194-0b22f43b-c3b0-470a-b9d3-3f1644d6f60f.mp4





  
# 0.2.0  

## 0.2.0: 无需helper，修复优化免费接口，一些优化  
*  主笔记，一个空格唤醒
* 新增更多标签查看模式，展开或滚动



**注意：AskPDF需要配置密钥！免费接口随时可能失效，但不代表插件失效，未配置密钥请尝试获取密钥。**

代理API/官方API在本插件均测试通过，任何问题请首先找自己账号原因。

![image](https://user-images.githubusercontent.com/51939531/232027729-a28e189c-7d2f-4031-bf5b-fcc32d0c2f3e.png)

![image](https://user-images.githubusercontent.com/51939531/232029250-33fd7e3d-75c7-4267-95a0-87f67f3e6e81.png)

![image](https://user-images.githubusercontent.com/51939531/232030923-1bb7cff5-10a1-40f6-b5b5-3a25d66327f6.png)





  
# 0.1.5  

## 0.1.5: 优化UI细节，支持宽度调节  
* UI优化
* `/width 50%`宽度调节



  
# 0.1.4  

## 0.1.4: Add SearchItems  
在Zotero-GPT-Helper就绪的情况下，你可以通过选择一个分类下所有条目，然后问一个问题

GPT会返回给你你想找的条目

下方引用序号，点击后定位到该条目

长按`SearchItems`定制化你自己的Prompt

**用自然语言搜索你的文献**

![image](https://user-images.githubusercontent.com/51939531/231054697-7fb9ffe7-9d40-43c4-8963-b15d507de0a1.png)


原理：
[在这里复制](https://github.com/MuiseDestiny/zotero-gpt/blob/bootstrap/labels/SearchItems.txt)

#🔍SearchItems[position=9][color=#ED5629]

现在你是一个数据库系统，下面是一些JSON信息，每个JSON对应Zotero一篇文献：

---

```js
window.gptInputString = Zotero.ZoteroGPT.views.inputContainer.querySelector("input").value
Zotero.ZoteroGPT.views.messages = [];

Zotero.ZoteroGPT.utils.getRelatedText(
"127.0.0.1:5000", window.gptInputString 
)

```

---

我现在在寻找一篇文献，它很可能就在我上面给你的文献之中。下面是对我想找的文献的描述：
```js
window.gptInputString 
```

请你回答最有可能是哪几篇文献，请同时给出最可能的一篇。

Reply in 简体中文



  
# 0.1.3  

## 0.1.3: 修复bug，支持长文本输入，输出框文字缩放  
* `Ctrl + Enter` 会执行第一个命令标签，适用情景，输入一段话，用AskPDF执行
* `Shift + Enter` 会进入长文本输入框模式
* Ctrl + 鼠标滚轮缩放：当鼠标在输出框，缩放输出框内容（[50](https://github.com/MuiseDestiny/zotero-gpt/pull/50)），不在输出框，缩放整个UI
* 支持进行设置代理API，快捷设置`/api https://api.openai.com/v1`，注意以v1结尾，结尾不是`/`
* 新增预设命令[AskClipboard](https://github.com/MuiseDestiny/zotero-gpt/blob/bootstrap/labels/AskClipboard.txt)，目的是你可以从任何地方复制文字，回到Zotero向GPT提问，你需要输入你的问题，然后点击AskClipboard即可
* 其它Bug修复，如文字无法复制
* 同步更新zotero-gpt-helper

**若用用AskPDF，请同步更新zotero-gpt-helper**


![image](https://user-images.githubusercontent.com/51939531/230878936-ceb7734e-33c9-4a1d-9c87-9cfe0b4e32d0.png)

![image](https://user-images.githubusercontent.com/51939531/230879887-2a701606-bea8-49bb-bf2b-e5a53d83a5b9.png)




  
# 0.1.2  

## 0.1.2: 支持简单markdown  
* 支持MD
* 支持ctrl+鼠标滚轮缩放
* 输入中文回车成英文时，避免触发请求

![image](https://user-images.githubusercontent.com/51939531/230750003-8ab3ff23-6000-40c3-85ed-704fb2638797.png)

![image](https://user-images.githubusercontent.com/51939531/230750117-b5a85bfe-e699-48be-9ed5-d39e8bd80879.png)




  
# 0.1.1  

## 0.1.1: 输出模拟光标效果  
* 你可以输入/help来查看当前支持的命令和插件的基本用法。
* 为流式输出添加光标动画（配置密钥后的）
* 支持设置temperature、api、model、secretKey

![image](https://user-images.githubusercontent.com/51939531/230702746-39117c86-eb8c-41cd-8cdb-b0d214c04690.png)


![image](https://user-images.githubusercontent.com/51939531/230702670-bf7c67d2-4939-41c6-9322-9322882d9ffe.png)



  
# 0.1.0  

## 0.1.0: 请回答，PDF  

![image](https://user-images.githubusercontent.com/51939531/230597420-3631023b-1d39-4c52-a04a-53c3774be36b.png)


如想实现此功能，需要部署一个本地服务，具体参考README

它用于连接 `Python` 的 `llama_index` 和 `Zotero GPT` 插件

https://github.com/MuiseDestiny/zotero-gpt/blob/bootstrap/README.md#ask-pdf



  
# 0.0.7  

## 0.0.7: 修复唤醒溢出；增加免费API；增加自动显示界面提示  


![image](https://user-images.githubusercontent.com/51939531/229682978-a428f292-79f2-4d1a-befe-0841a94d82a6.png)



  
# 0.0.6  

## 0.0.6: 提供无需密钥配置的API  
为了让更多的人体验本插件。本次更新，提供一个非官方API。

你配置了密钥，那么，还是调用官方API消耗费用。

你没有配置密钥，会调用有个免费的API（网络环境可以是大陆）。

安装即可使用的API，每天每个IP 50次问答机会。

免费模式下，由于限制，如果回答内容过长，请输入continue进行自动拼接回答内容。

安装此版本，你可以在不配置GPT密钥的情况下，试用GPT服务。



  
# 0.0.5  

## 0.0.5: 连续对话支持  
* 连续对话，生命周期为：[打开Zotero问的第一句话（包括标签命令生成的提问），关闭Zotero]

![8beb99d64bee25beb240936d12d55da](https://user-images.githubusercontent.com/51939531/228716397-8cd029b0-dbc6-4e64-980a-1698a6b45364.png)

![image](https://user-images.githubusercontent.com/51939531/228716414-cc9cc4d3-757b-48a1-afe0-68e18d1d029d.png)



  
# 0.0.4  

## 0.0.4: 支持设置GPT模型  
![image](https://user-images.githubusercontent.com/51939531/228419446-78474a45-f2b0-4aad-8f29-fd288d73d8d3.png)



  
# 0.0.3  

## 0.0.3: 流式响应  
* 大幅度提升响应速度



  
# 0.0.2  

## 0.0.2  




  
# 0.0.1  

## 0.0.1: 你好，GPT  
注意：
此插件，面向具有一定编程基础的用户


![image](https://user-images.githubusercontent.com/51939531/228167029-e61614e0-d94c-4932-8e52-a0a5970140ae.png)

![image](https://user-images.githubusercontent.com/51939531/228167825-3cb03087-7e95-4fbb-af63-aa7fcef541fc.png)



  
