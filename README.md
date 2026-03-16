# AI客户端调用MCP服务说明

本项目用于说明三个核心主题：

1. AI客户端调用MCP服务的原理
2. MCP的JSON文件创建原则
3. MCP客户端与服务端的交互原理

## 文档目录

- docs/mcp-client-invocation-principles.md
- docs/mcp-json-creation-principles.md
- docs/mcp-interaction-principles.md

## 适用对象

- 希望在本地或远程接入MCP服务的开发者
- 需要编写MCP配置JSON的使用者
- 希望理解MCP调用链路和交互机制的学习者

## 快速结论

- MCP是客户端和工具服务之间的标准通信协议，不绑定某个模型。
- JSON配置是客户端能否稳定调用工具的关键入口。
- 调用稳定性主要取决于权限、网络、超时策略和工具输出约束。
