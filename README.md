# 道德经网站配置更新

## 域名配置说明

网站已配置为使用以下域名：
- 主域名：https://liberalchang.github.io

## 配置文件位置

- `_config.yml` - 主要配置文件，包含 URL 和基本设置
- `_layouts/default.html` - 网站布局模板

## 部署说明

若要部署更新，请确保：
1. `_config.yml` 中的 `url` 设置正确
2. `baseurl` 为空字符串以确保正确的根路径引用
3. 使用 `jekyll build` 重新构建站点

## 更新历史

- 2026年5月22日 - 确认域名配置为 https://liberalchang.github.io