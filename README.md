# year-wel_review

VZService 年度回顾与迎新页。单仓库承载多年份的多目录静态页：每年只建当年回顾与次年迎新，一个仓库挂多个 Pages，每个 Pages 项目绑定本仓库，根目录指向对应年份子目录。

## 结构
- `YYYY/review`：当年回顾页
- `YYYY/welcome`：次年迎新页

## 线上
- 2026review.vzservice.top
- 2027welcome.vzservice.top

## 约定
- 时间线只写公开仓库与公开站点
- Actions、Pull requests、Issues、Projects 均已关闭
- 部署走 Cloudflare Pages Git 集成，不绑任何数据库与存储

## 许可证
MITNC-1.0，全文见 LICENSE。
