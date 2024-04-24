# course课程模块
淘宝拼多多买商品，我们买课程，本质上也是一种商品。

课程本身的属性被划分为3张表。

1. course_base

课程基础信息表，存放必要信息，前端首页或者搜索时，展示的课程只包含简略但必要的信息，多用此表内容。
![image](https://github.com/Xiamu-ssr/Dragon-Edu/assets/77220168/6e11ac13-7043-4307-8514-af0eeebf37e9)

2.course_extra

课程额外信息表，存放额外信息，用户点击进入课程页时，展示的课程完整信息，此时需要加上此表内容。
![image](https://github.com/Xiamu-ssr/Dragon-Edu/assets/77220168/2e29e2cd-4ffd-4e38-9119-b850c8bab863)

3.teachplan

课程计划表，记录单个课程的详细章节，分为大章节和小章节，大章节主要用于归纳，小章节才是绑定视频用于观看的章节。设置course_id为索引，加速查询。
![image](https://github.com/Xiamu-ssr/Dragon-Edu/assets/77220168/8eeae68c-1210-4c15-bcb7-711f19940582)

除此之外，course模块还包含其余表，接下来一一介绍。

4.course_category

课程分类表，一种树形结构，记录课程的大分区和小分区，课程信息表本身只保存分类的id，分类的name等信息存于此表。提高系统解耦性，方便修改分类信息后不再需要联动修改课程信息。
![image](https://github.com/Xiamu-ssr/Dragon-Edu/assets/77220168/9b781320-7fc8-4828-87cb-de685418c2b5)

5.teacher

教师表，记录教师的信息，课程信息表本身只保存教师的id，教师的信息存于此表，提高系统解耦性，方便修改教师信息后不再需要同时修改课程信息。
![image](https://github.com/Xiamu-ssr/Dragon-Edu/assets/77220168/0f77b172-4d67-4033-acbd-5d9e87bcce73)

6.course_publish

课程发布表。实际上课程信息3表只面向**机构端**操作，课程发布，通过审核后才能被**用户端**看见，所以此表是把课程所有信息聚合后保存。**用户端**查询的是这个课程发布表，同时**机构端**在不影响**用户端**查看的信息的同时，可以继续对原本的课程信息进行修改，修改的结果作用于3表里，发布后更新此表。
![image](https://github.com/Xiamu-ssr/Dragon-Edu/assets/77220168/ad1586a2-fa98-4684-a865-6cdba24796a5)

7.mq_message
8.mq_message_history

这两张表用于一类“多段式任务”，是一种通用性工具性的表。具体在**任务调度中心**会讲到。
![image](https://github.com/Xiamu-ssr/Dragon-Edu/assets/77220168/8eba7bdd-ae78-46bb-9feb-54000de1f976)

