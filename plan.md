
# 目標

建立 mcp 用於方便調用知識庫內容

## 技術棧

- mcp 以 npx 方式運行
- 知識庫內容使用 API 調用，Interface 參考「Dify external-knowledge-api」
- 使用 env 提供 endpoint 與 api key

## Dify external-knowledge-api

請造訪 <https://docs.dify.ai/zh-hans/guides/knowledge-base/api-documentation/external-knowledge-api-documentation> 參考詳細 API 內容

## 流程

1. mcp 提供可以調用知識庫的指令
2. 使用者透過 Agent 呼叫 mcp 指令
3. mcp 透過 env 中的 endpoint 與 api key 調用知識庫 API POST <your-endpoint>/retrieval
4. mcp 回傳知識庫內容給 Agent
5. Agent 根據知識庫內容進行後續操作
