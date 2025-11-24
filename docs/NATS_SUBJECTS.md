# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-wms-core.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-wms-core.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-wms-core.state.mcp.create` - Criação de novo MCP
- `mcp-wms-core.state.mcp.update` - Atualização de MCP existente
- `mcp-wms-core.state.mcp.delete` - Exclusão de MCP
- `mcp-wms-core.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-wms-core.state.events.>` - Todos os eventos de estado
- `mcp-wms-core.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-wms-core.state.events.template` - Eventos relacionados a templates
- `mcp-wms-core.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-wms-core.state.cache.invalidate` - Invalidação de cache
- `mcp-wms-core.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-wms-core.mcp.generate` - Geração de projeto MCP
- `mcp-wms-core.mcp.validate` - Validação de projeto MCP
- `mcp-wms-core.mcp.deploy` - Deploy de projeto MCP
- `mcp-wms-core.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-wms-core.mcp.handlers.>` - Todos os handlers MCP
- `mcp-wms-core.mcp.handlers.tools` - Handlers de tools
- `mcp-wms-core.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-wms-core.ai.chat` - Requisições de chat
- `mcp-wms-core.ai.rag` - Operações de RAG
- `mcp-wms-core.ai.memory` - Operações de memória
- `mcp-wms-core.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-wms-core.ai.models.>` - Operações com modelos
- `mcp-wms-core.ai.models.load` - Carregamento de modelo
- `mcp-wms-core.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-wms-core.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-wms-core.infrastructure.storage.>` - Operações de storage
- `mcp-wms-core.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-wms-core.services.orchestration.>` - Operações de orquestração
- `mcp-wms-core.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-wms-core.monitoring.metrics.>` - Publicação de métricas
- `mcp-wms-core.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-wms-core.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-wms-core.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-wms-core.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-wms-core.<componente>.<evento>` ou `mcp-wms-core.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-wms-core-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-wms-core.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-wms-core.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-wms-core.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-wms-core.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

