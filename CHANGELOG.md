# Changelog

## [2026.12.0] - 2026-12

### Fixed

- 适配 Home Assistant 2026.12：`EntityCategory` 改从 `homeassistant.const` 导入（旧路径 `homeassistant.components.sensor` 已不再导出该名称），修复 sensor 平台导入失败导致全部 Life Hub 实体 unavailable 的问题
- 从 manifest 的 requirements 移除 `cryptography>=42.0`（HA 自带依赖，hassfest 不允许在自定义集成里声明；代码里未直接使用）

## [2026.07.1] - 2026-07

### Changed

- 统一命名规范 + README + 翻译补齐 + 代码审查修复

## [2026.07.0] - 2026-07

- Initial commit: Life Hub HA integration（聚合多数据源，sensor 平台 + 服务）
