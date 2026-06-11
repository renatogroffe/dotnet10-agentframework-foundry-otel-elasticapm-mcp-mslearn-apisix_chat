# dotnet10-agentframework-foundry-otel-elasticapm-mcp-mslearn-apisix_chat
Exemplo em .NET 10 de Console Application que faz uso do Microsoft Agent Framework, com integração com Microsoft Foundry, interação com um servidor MCP - utilizei o Microsoft Learn Docs MCP Server para testes - e monitoramento via OpenTelemetry + stack Elastic. Inclui Docker Compose para criação do ambiente de testes com o APISIX como AI Gateway.

Aplicação em execução:

![Console App](img/chat-01.png)

Trace gerado no Kibana:

![Trace no Kibana](img/kibana-01.png)