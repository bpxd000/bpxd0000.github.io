---
title: {{ title }}
#【必需】页面标题
date: {{ date }}
#【必需】页面创建日期
updated:
#【可选】页面更新日期
tags:
#【可选】文章标签
categories:
#【可选】文章分类
keywords:
#【可选】文章关键字
description:
#【可选】文章描述
top:
# 1 = 首页置顶
top_img:
#【可选】文章顶部横幅图片
comments:
#【可选】显示文章评论模块(默认 true)
cover: https://blogtc.974532.xyz/1786321495339.png
#【可选】文章缩略图；无top_img时顶部自动展示；支持 false / 链接 / 留空
toc:
#【可选】显示文章 TOC目录
toc_number:
#【可选】目录序号显示
toc_style_simple:
#【可选】目录简洁模式
copyright:
#【可选】文章版权模块
copyright_author:
#【可选】版权作者名称
copyright_author_href:
#【可选】作者主页链接
copyright_url:
#【可选】原文跳转链接
copyright_info:
#【可选】自定义版权文字
mathjax:
#【可选】数学公式渲染
katex:
#【可选】数学公式渲染
aplayer:
#【可选】页面音乐播放器
highlight_shrink:
#【可选】代码框折叠 true/false
aside:
#【可选】侧边栏开关，默认 true
swiper_index: 10
#【可选】首页轮播排序，数值越小越靠前
top_group_index: 10
#【可选】首页右侧卡片排序，数值越小越靠前
ai:
#【可选】开启AI文章摘要
background: "#fff"
#【可选】文章独立背景色，6位十六进制色号
---

<!-- 开启渐变分割色块，删除注释符号即可启用 -->
<!-- <div class="gradient-picker-box" style="width:100%;height:8px;border-radius:4px;margin:24px 0;background:linear-gradient(135deg,#667eea,#764ba2);"></div> -->

## 🔘 渐变按钮示例
<a class="gradient-btn" href="https://网址" target="_blank">文字名称</a>

<br>
<br>

## 🔗 文字链接模板
[显示文字](https://网址)


<div class="video-container">
[视频iframe嵌入代码粘贴此处]
</div>

<style>
.video-container {
    position: relative;
    width: 100%;
    padding-top: 56.25%; /* 16:9视频比例 */
}
.video-container iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}
</style>
