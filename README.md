# 其他聚宝盆（网页版）
与 Muse 内「Muse聚宝盆」区分：本项目独立部署，代码 GitHub、数据 Firebase、展示网页版。
- Firebase 项目 junsilian-tech（Firestore + Authentication 邮箱/Google）
- 功能：生活/生意双账本、记一笔（默认支付宝）、流水筛选/编辑/删除、月汇总、分类统计、近6月趋势、预算、资产总览、分类/账户管理、CSV 导出导入
- 迁移：登录后到「设置」点「导入4笔记录」，把 Muse聚宝盆已有4笔生活账本记录导入（幂等，不重复）
- 部署：firebase deploy --only hosting（需先在 Firebase 控制台开通 Hosting，免费 Spark 版）
