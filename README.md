# vue-weather-search
基于 Vue3 + Vite 实现城市天气查询单页应用

## 项目介绍
调用公开天气接口，输入城市名称，实时展示当前气温、天气状况、多日预报信息，界面简洁易用。

## 技术栈
- 前端框架：Vue3 `<script setup>`
- 构建工具：Vite
- 网络请求：Axios
- 样式：原生 CSS
- 版本管理：Git + GitHub

## 功能说明
1. 城市输入框，支持中英文城市搜索
2. 获取实时温度、湿度、风向、天气描述
3. 展示未来多天天气预报
4. 异常处理：城市不存在、网络错误提示

## 项目启动
```bash
# 安装依赖
npm install

# 本地开发运行
npm run dev

# 打包部署
npm run build
