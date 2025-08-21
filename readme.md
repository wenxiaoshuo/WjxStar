# 🎯 问卷星自动填写框架（WenXiaoShuo Edition）





>专为「问卷星」设计的 Python 自动化脚本，支持单选 / 多选 / 填空 / 量表等全部题型。  
> 已帮助百余名毕业生顺利完成论文数据收集，持续维护中。



---



## 功能一览

|题型|支持情况|备注|
|-|-|-|
|单选题|✅|支持二选一、多选一，可设定选择个数与权重|
|多选题|✅|可设定选择个数与权重|
|填空题|✅|可自定义词库随机填充|
|量表题（矩阵）|✅|支持 `MrsJone` 随机波动算法|
|分页 / 下一页|✅|自动翻页|
|代理 IP|✅|基于 requests 动态获取并设置|



## 安装依赖

需要你有一个最新版本的谷歌浏览器



## 快速上手

1.clone或下载本项目代码

2.打开MrsJone系统并替换问卷地址(如果有IP地址需求可以进行购买)

```Python
from dristar_setting import *

browser = Browser()
# browser.get_ip("https://your-proxy-api.com")   # 如需代理请取消注释
browser.init_browser()
browser.get_url("https://www.wjx.cn/vm/YourQuestionnaireID.aspx")

# 示例：作答
browser.多个单选(1, [0.3, 0.7])           # 第 1 题 A30% B70%
browser.多个单选(2)                       # 第 2 题完全随机
browser.多选(3, k=2)                      # 第 3 题随机选 2 项
browser.量表1(4, data=3)                  # 第 4 题选第 3 个刻度
mrsjone = MrsJone(mach=5, num=5, one_many=2, two_right=2)
for i, j in zip(["5_1", "5_2", "5_3", "5_4", "5_5"], mrsjone):
    browser.常用量表(i, j)

browser.确认()
browser.quit_browser()
```

3.运行

```Python
python main.py
```

## API 速查

|方法名|功能说明|示例|
|-|-|-|
|`多个单选(num, weight)`|单选题，支持权重|`browser.多个单选(1, [0.2, 0.8])`|
|`多选(num, k, weight)`|多选题，选 k 个|`browser.多选(3, k=3, weight=[1,1,1,1])`|
|`填空(num, list2)`|填空题，随机抽取 list 中内容填充|`browser.填空(6, ["北京", "上海", "广州"])`|
|`量表1(num, data)`|量表题（普通 5 点），直接指定 1-5 分|`browser.量表1(4, 3)`|
|`常用量表(id, val)`|矩阵量表题（如 5_1）|`browser.常用量表("5_1", 4)`|
|`下一页()`|点击“下一页”按钮|`browser.下一页()`|
|`确认()`|提交问卷|`browser.确认()`|

## MrsJone随机波动算法

专为量表题设计，模拟真人答题的「趋中+极端」分布：

```Python
MrsJone(mach=33, num=5, one_many=10, two_left=2, two_right=5)
# mach: 题目数量
# num : 量表最大值（如 5 分量表）
# one_many: 第一次随机波动题数
# two_left / two_right: 第二次极端波动题数区间
```

## 注意事项

1. **合法性**：请确保脚本仅用于自己课题的合法数据收集。

2. **防检测**：

    - 使用代理池、随机 UA、随机等待可有效降低被封风险。

    - 本框架已内置 `time0_5()` / `time1_5()` 随机 sleep。

1. **浏览器**：默认使用本地 Chrome

## 贡献与反馈

- 📮 公众号：**MrsJone的破站**

- 💬 QQ：**1422151772**

- 🐦 WeChat：**wenxiaoshuo12138**

- 🐙 GitHub：[wenxiaoshuo](https://github.com/wenxiaoshuo) —— 欢迎提 Issue / PR！

## 致谢

感谢100+同学的信任与捐赠，部分款项已用于女性健康公益项目。



