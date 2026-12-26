# CourseFlow

把课表、待办和小组进度放在一起的 Windows 桌面应用。

[**下载 v1.0.1 · Windows x64**](https://github.com/sssssshs/courseflow-releases/releases/download/v1.0.1/CourseFlow-v1.0.1-Windows-x64.zip) · [版本与校验文件](https://github.com/sssssshs/courseflow-releases/releases/latest) · [反馈问题](https://github.com/sssssshs/courseflow-releases/issues)

![今天页面按时间列出日程，用不同底色区分待办优先级](images/today.png)

## 从一份实验报告开始

早上打开「今天」，先看课表，找出两节课之间的空档。选中「完成实验报告」，就可以从待办详情开始一次专注。晚上回看本周记录，能看到每次实际投入了多少时间。

| 安排一周 | 一起推进项目 |
| --- | --- |
| ![周课表](images/week.png) | ![小组项目](images/team.png) |
| 按教学周查看课程，识别时间冲突。批量导入 CSV 或固定模板 XLSX 待办时，先预览再确认。 | 邀请好友入组，分配共享待办。组长可在公告中提醒指定成员或全组，成员从收件箱直达原文。 |

## 专注与回顾

| 计时前 | 计时后 | 学习成就 |
| --- | --- | --- |
| ![书页起伏](images/breath.png) | ![专注历史](images/history.png) | ![成就徽章](images/badges.png) |
| 可选书页、纸环或潮汐呼吸引导。 | 按天对比有效时长，准备和暂停时间单独处理。 | 查看徽章解锁条件，决定是否向好友展示。 |

## 从 v1.0.0 升级

v1.0.1 直接连接新的云端服务。旧版依赖临时转发，建议在 2026 年 12 月 29 日前更新。退出旧版，将新 ZIP 完整解压到新目录，在同一 Windows 用户下启动即可沿用默认本地数据。使用原账号登录，无需重新注册。曾指定自定义数据目录的用户请沿用原来的 `--data-dir`。

默认无需更改配置。请勿导入来历不明的 `config/server.json`。若启动时出现不认识的服务器地址，请选择“否”并检查配置文件。

## 第一次使用

1. 下载带版本号的 Windows x64 ZIP，完整解压，保留目录结构。
2. 双击 **CourseFlow.exe**。无需安装 Qt，先用游客模式即可体验个人功能。
3. 需要多人协作时再注册登录。课程和个人待办保存在本机，游客专注记录与账号记录分开统计。账号同步、协作和徽章依赖预设的教学演示服务，服务可用期有限，请使用演示数据和独立密码。

## 关于项目

CourseFlow 是一款课程实训作品。桌面端使用 C++17、Qt Widgets 6.5.3 和 SQLite，协作服务使用 Python、Flask 和 SQLite。

本仓库用于作品展示和客户端分发。GitHub 自动生成的 Source code 压缩包只含展示资料。反馈问题时请附版本、Windows 版本和复现步骤，截图请遮挡个人信息。
