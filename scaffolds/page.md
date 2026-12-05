---
title: {{ title }}
#【必需】页面标题
date: {{ date }}
#【必需】页面创建日期
type:
#【必需】特殊页面填写：tags / categories / link / about / album / moment / music
updated:
#【可选】页面更新日期
comments:
#【可选】页面评论模块开关，默认 true
description:
#【可选】页面描述（SEO）
keywords:
#【可选】页面关键词（SEO）
top_img: https://img.090227.xyz/file/ae62475a131f3734a201c.png
#【可选】页面顶部横幅图片，false关闭顶部图
mathjax:
#【可选】加载mathjax公式渲染
katex:
#【可选】加载katex公式渲染
aside:
#【可选】侧边栏开关，默认 true
aplayer:
#【可选】页面启用音乐播放器
highlight_shrink:
#【可选】代码框默认折叠 true/false
top_single_background:
#【可选】独立页面顶部模块背景图
---

<!-- 🔹渐变分割线，删除注释即可启用 -->
<!-- <div class="gradient-picker-box" style="width:100%;height:8px;border-radius:4px;margin:24px 0;background:linear-gradient(135deg,#667eea,#764ba2);"></div> -->

## 🔘渐变按钮模板（新标签打开链接）
<a class="gradient-btn" href="填入网址" target="_blank">按钮文字</a>

<br>
<br>

## 📦AnZhiYu资源卡片模板
<div class="anzhiyu-card">
<div class="card-content">
<h3>标题名称</h3>
<p>简介描述内容</p>
<p>提取密码：xxxx</p>
<a class="btn" href="下载链接" target="_blank">📥前往下载</a>
</div>
</div>

<br>

## 🔗普通文字链接
[显示文字](https://填入网址)

## 🎬视频容器模板
<div class="video-container">
<!-- iframe嵌入代码粘贴此处 -->
</div>
<style>
.video-container {
    position: relative;
    width: 100%;
    padding-top: 56.25%;
}
.video-container iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}
</style>
