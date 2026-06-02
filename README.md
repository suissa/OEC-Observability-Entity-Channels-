
RFC-OEC-0001 — OpenEntityChannels Core Model

Status: Draft
Versão alvo: 0.1.0
Escopo: definição semântica central do OpenEntityChannels.

1. Resumo

OpenEntityChannels, abreviado como OEC, define o contrato canônico de comunicação com uma entidade de um sistema distribuído Agent-oriented.

OEC não é apenas uma especificação REST, WebSocket, gRPC ou MCP. OEC é uma camada declarativa que descreve como uma entidade pode ser acessada, observada, endereçada, protegida e vinculada a seus agentes internos.

Uma entidade distribuída NÃO DEVE ser chamada diretamente por outro módulo, serviço, UI, worker ou agente. Toda comunicação DEVE passar por um canal declarado em OpenEntityChannels.

2. Objetivo

O objetivo do OEC é padronizar:

1. como uma entidade expõe canais;


2. como uma entidade é endereçada;


3. como uma requisição entra no sistema;


4. como um agente recebe uma intenção;


5. como a resposta preserva identidade;


6. como rotas temporárias são criadas e destruídas;


7. como observabilidade é separada entre UI e agentes;


8. como múltiplos transportes implementam o mesmo contrato semântico.



3. Definição canônica

Uma entidade comunicável é definida por:

EntityName
EntitySchema
EntityId
CanonicalLabel
OpenEntityChannels
EntityAgentBinding

Em termos formais:

Entity -(declares)-> OpenEntityChannels
OpenEntityChannels -(binds)-> EntityAgent
OpenEntityChannels -(exposes)-> TransportChannel
TransportChannel -(carries)-> IntentEnvelope
IntentEnvelope -(targets)-> Entity
EntityAgent -(executes)-> Behavior
Behavior -(emits)-> SemanticReceipt

4. Relação entre OpenEntityChannels e EntityCommunicationProtocol

O manifesto atual usa protocol: EntityCommunicationProtocol. Esta RFC define que:

protocol: EntityCommunicationProtocol

é o identificador wire-level inicial do protocolo, enquanto OpenEntityChannels é o nome arquitetural e semântico do padrão.

Portanto:

OpenEntityChannels = canonical architecture name
EntityCommunicationProtocol = manifest protocol identifier

Isso preserva compatibilidade com o schema atual, que fixa protocol como EntityCommunicationProtocol. 

5. Estrutura mínima do manifesto

Todo manifesto OEC DEVE conter:

protocol: EntityCommunicationProtocol
version: 0.1.0
defaults: {}
entities: {}

O campo defaults define políticas globais. O campo entities define as entidades comunicáveis.

Nenhum campo fora do contrato declarado DEVE ser aceito por padrão. O schema atual define additionalProperties: false, então o runtime OEC DEVE tratar campos desconhecidos como erro de compilação ou erro de validação do manifesto. 

6. Entidade OEC

Cada entidade DEVE declarar:

schemaRef: ./User.um
idField: id
canonicalLabel: name
channels: {}

Significado:

schemaRef aponta para a especificação semântica da entidade.

idField define o identificador sistêmico e determinístico da entidade.

canonicalLabel define o nome humano da entidade, usado por UI, logs humanizados e mensagens de contexto.

channels define os transportes permitidos para essa entidade.

7. Princípio fundamental

A entidade é o centro semântico. O transporte é apenas uma projeção.

Portanto, estas duas rotas devem ser consideradas semanticamente equivalentes se carregarem a mesma intenção para a mesma entidade:

POST /oec/r/{routeHash}/create
grpc EntityService.Create
mcp User.create
ws /oec/user

O runtime NÃO DEVE permitir que transportes diferentes criem comportamentos divergentes para a mesma entidade. A fonte da verdade é o manifesto OEC somado ao schema semântico da entidade.


---

RFC-OEC-0002 — Entity Identity, Canonical Label and Response Identity

Status: Draft
Versão alvo: 0.1.0
Escopo: identidade de entidade, resposta canônica e separação UI/sistema.

1. Resumo

Toda resposta OEC DEVE preservar uma identidade dupla:

id              -> usado por sistemas
canonicalLabel  -> usado por UI/humanos

O schema atual já expressa essa política em ResponseIdentityPolicy, exigindo alwaysReturn: ["id", "canonicalLabel"], uiUses: "canonicalLabel" e systemUses: "id". 

2. Regra normativa

Toda resposta de entidade DEVE retornar:

{
  "id": "user_01H...",
  "canonicalLabel": "João Silva"
}

Mesmo quando a operação retorna erro, a resposta DEVE retornar a identidade quando a entidade já tiver sido resolvida.

Exemplo:

{
  "ok": false,
  "error": {
    "code": "OEC_SEMANTIC_CONTRADICTION",
    "message": "User cannot be activated because CPF is not verified."
  },
  "entity": {
    "id": "user_01H...",
    "canonicalLabel": "João Silva"
  }
}

3. Separação UI vs sistema

A UI NÃO DEVE usar id como rótulo principal.

Sistemas, agentes, workers, projections, event stores e rotas internas NÃO DEVEM usar canonicalLabel como identidade primária.

Regra:

UI reads canonicalLabel
System reads id
Response always carries both

4. Identidade não é rota

id identifica a entidade.

routeHash identifica uma rota derivada e autorizada.

leaseId identifica uma sessão/rota temporária.

Esses conceitos NÃO DEVEM ser misturados.

entityId   != routeHash
routeHash  != leaseId
leaseId    != apiKey

5. Canonical Label

canonicalLabel DEVE ser uma propriedade estável o suficiente para representar a entidade para humanos, mas NÃO precisa ser imutável.

Exemplos:

User:
  idField: id
  canonicalLabel: name

Product:
  idField: id
  canonicalLabel: title

Order:
  idField: id
  canonicalLabel: orderNumber

Doctor:
  idField: id
  canonicalLabel: professionalName

6. Violação de identidade

Uma resposta é inválida se:

id ausente
canonicalLabel ausente
uiUses != canonicalLabel
systemUses != id

Erro canônico:

{
  "ok": false,
  "error": {
    "code": "OEC_RESPONSE_IDENTITY_VIOLATION",
    "message": "Entity response must always include id and canonicalLabel."
  }
}


---

RFC-OEC-0003 — Transport Channels

Status: Draft
Versão alvo: 0.1.0
Escopo: REST, WebSocket, gRPC e MCP.

1. Resumo

OEC suporta múltiplos canais, mas todos eles são projeções do mesmo contrato semântico.

O schema atual define rest, websocket, grpc e mcp como canais possíveis de uma entidade. 

2. Canais suportados

channels:
  rest: {}
  websocket: {}
  grpc: {}
  mcp: {}

Cada canal PODE ser habilitado ou desabilitado por entidade.

Um canal desabilitado NÃO DEVE gerar rotas, serviços, handlers, tools ou listeners.

3. REST Channel

REST é o canal de entrada mais compatível com UI, sistemas externos e integrações simples.

Exemplo:

rest:
  enabled: true
  port: 8080
  base: /oec/user
  routes:
    - name: create
      method: POST
      body: payloadEnvelope

    - name: get
      method: GET
      body: entitySchema

    - name: observe
      method: GET
      stream: sse

O schema atual exige enabled, port, base e routes para o canal REST. Cada rota REST exige pelo menos name e method. 

4. Métodos HTTP

OEC suporta:

GET
POST
PUT
PATCH
DELETE

A semântica recomendada é:

GET     -> leitura, observação ou resolução
POST    -> intenção, comando, criação, execução
PUT     -> substituição semântica completa
PATCH   -> mutação parcial
DELETE  -> remoção, soft-delete ou desativação semântica

DELETE NÃO DEVE significar necessariamente deleção física. Em sistemas event-sourced, DELETE geralmente DEVE emitir evento de remoção lógica.

5. WebSocket Channel

WebSocket é usado para comunicação contínua, interações em tempo real, estado conversacional ou canais de UI/agente.

Exemplo:

websocket:
  enabled: true
  port: 8081
  base: /oec/ws/user

WebSocket NÃO DEVE carregar semântica diferente do REST. Ele apenas muda o modo de transporte.

Mensagem canônica:

{
  "type": "intent",
  "traceId": "trace_123",
  "entity": {
    "name": "User",
    "id": "user_123"
  },
  "intent": "User.updatePhone",
  "payload": {
    "phone": "+5515999999999"
  }
}

6. gRPC Channel

gRPC é recomendado para comunicação interna de baixa latência entre agentes, sidecars e serviços confiáveis.

Exemplo:

grpc:
  enabled: true
  port: 9090
  service: UserEntityChannelService

A definição gRPC DEVE ser gerada a partir do manifesto OEC. O proto NÃO DEVE ser a fonte da verdade.

7. MCP Channel

MCP é usado para exposição interna de tools para agentes, LLMs, runtimes de automação e copilotos.

Exemplo:

mcp:
  enabled: true
  visibility: internal
  name: user.entity.channel

O schema atual fixa visibility do MCP como internal, então MCP NÃO DEVE ser exposto como canal público. 

8. Body Modes

OEC define três modos de corpo:

entitySchema
payloadEnvelope
rawPayload

Esses modos já aparecem no schema como BodyMode. 

8.1 entitySchema

Usado quando o corpo representa uma entidade ou projeção semanticamente tipada.

{
  "id": "user_123",
  "name": "João Silva",
  "cpf": "04864713902"
}

8.2 payloadEnvelope

Modo recomendado para comandos e intents.

{
  "intent": "User.verifyCPF",
  "payload": {
    "cpf": "048.647.139-02"
  },
  "metadata": {
    "traceId": "trace_123",
    "source": "ui"
  }
}

8.3 rawPayload

rawPayload é permitido pelo schema, mas esta RFC define que ele DEVE ser restrito a bordas de intake, adapters legados, importação de dados ou debugging controlado.

rawPayload NÃO DEVE atravessar o domínio interno da entidade sem antes passar por normalização, canonicalização, validação e envelope semântico.

Regra:

rawPayload -> intake adapter -> payloadEnvelope -> EntityAgent


---

RFC-OEC-0004 — Route Hashing, Linear Lease and Security

Status: Draft
Versão alvo: 0.1.0
Escopo: rotas derivadas, HMAC, lease linear e destruição automática.

1. Resumo

OEC NÃO DEVE expor API key, segredo, capability token bruto ou identificador sensível diretamente em rotas públicas.

O schema atual define RouteHashingPolicy com algoritmo fixo hmacSha256, secretRef e entrada composta por apiKey, entityName e entityId. 

2. Route Hash

A rota pública PODE ser derivada assim:

routeHash = base64url(
  HMAC-SHA256(
    secretRef,
    canonicalJoin(apiKey, entityName, entityId)
  )
)

Exemplo de rota gerada:

POST /oec/r/3o1PSrG7Qw/create

Essa rota aponta para uma entidade e uma operação, mas não revela diretamente:

apiKey
entityId
secret
capability
agent address
internal topic

3. Canonical Join

O input do hash DEVE ser canonicalizado antes da assinatura.

Formato recomendado:

apiKey=<apiKey>;entityName=<EntityName>;entityId=<EntityId>

A ordem dos campos DEVE seguir a ordem declarada em:

hashing:
  input:
    - apiKey
    - entityName
    - entityId

4. Route Lease

O schema atual define RouteLeasePolicy com:

mode: linearAutoDestroy
idleTtlMs
destroyOnExpire
zeroizeSecrets

Isso significa que uma rota pode existir como capacidade linear temporária. 

Exemplo:

lease:
  mode: linearAutoDestroy
  idleTtlMs: 300000
  destroyOnExpire: true
  zeroizeSecrets: true

5. Regra de linearidade

Uma lease OEC DEVE ser tratada como recurso linear.

Isso significa:

created -> active -> idle -> expired -> destroyed

Depois de destruída, a lease NÃO DEVE ser reutilizada.

6. Destruição automática

Se destroyOnExpire: true, o runtime DEVE remover:

routeHash mapping
temporary route table entry
session-bound capabilities
in-memory secrets
agent-local channel bindings

Se zeroizeSecrets: true, o runtime DEVE sobrescrever, descartar ou invalidar material sensível em memória sempre que possível.

7. Separação de segurança

OEC define quatro camadas distintas:

Authentication     -> quem está chamando
Authorization      -> o que pode chamar
Route Derivation   -> qual rota temporária foi derivada
Semantic Validity  -> se a intenção é válida para a entidade

Uma rota HMAC válida NÃO significa automaticamente que a intenção é semanticamente válida.

Fluxo obrigatório:

request
  -> verify headers
  -> verify routeHash
  -> verify lease
  -> resolve entity
  -> validate body mode
  -> validate intent
  -> execute behavior
  -> emit receipt

8. Erros canônicos de segurança

OEC_REQUIRED_HEADER_MISSING
OEC_ROUTE_HASH_INVALID
OEC_LEASE_EXPIRED
OEC_LEASE_DESTROYED
OEC_SECRET_REF_UNRESOLVED
OEC_CAPABILITY_DENIED
OEC_ENTITY_NOT_REACHABLE

Exemplo:

{
  "ok": false,
  "error": {
    "code": "OEC_LEASE_EXPIRED",
    "message": "The entity communication route lease has expired."
  }
}


---

RFC-OEC-0005 — Observability Channels

Status: Draft
Versão alvo: 0.1.0
Escopo: observabilidade separada para UI e agentes.

1. Resumo

OEC deve permitir observabilidade sem vazar detalhes internos indevidos para UI.

O schema atual define ObservabilityPolicy com enabled, ui e agents. Cada canal de observabilidade possui path e stream. 

2. Política

Exemplo:

observability:
  enabled: true
  ui:
    path: /oec/observe/ui
    stream: sse
  agents:
    path: /oec/observe/agents
    stream: ndjson

3. Separação UI vs agentes

O canal de UI DEVE expor apenas eventos seguros para humanos e interfaces.

O canal de agentes PODE expor eventos mais detalhados, incluindo causalidade, healing traces, runtime decisions e semantic receipts.

Exemplo de evento para UI:

{
  "type": "entity.status.changed",
  "entity": {
    "id": "user_123",
    "canonicalLabel": "João Silva"
  },
  "message": "Usuário validado com sucesso."
}

Exemplo de evento para agentes:

{
  "type": "semantic.receipt.emitted",
  "traceId": "trace_123",
  "entity": {
    "name": "User",
    "id": "user_123"
  },
  "behavior": "UserCPF.validate",
  "proof": {
    "normalized": true,
    "canonicalized": true,
    "checksum": "valid"
  }
}

4. Stream Modes

OEC suporta:

none
sse
ndjson

Esses modos já estão declarados no schema como StreamMode. 

Recomendação:

none   -> resposta simples
sse    -> UI e browser
ndjson -> agentes, logs, pipes e stream processors

5. Causalidade

Todo evento de observabilidade DEVE carregar pelo menos um identificador causal:

traceId
causationId
correlationId

Formato recomendado:

{
  "traceId": "trace_123",
  "causationId": "event_456",
  "correlationId": "intent_789"
}

6. Eventos mínimos

Todo runtime OEC DEVE conseguir emitir:

oec.channel.opened
oec.channel.closed
oec.lease.created
oec.lease.expired
oec.lease.destroyed
oec.request.accepted
oec.request.rejected
oec.intent.received
oec.behavior.executed
oec.semantic.receipt.emitted
oec.response.sent


---

RFC-OEC-0006 — Runtime Compilation and Agent Binding

Status: Draft
Versão alvo: 0.1.0
Escopo: compilação do manifesto para runtime Agent-oriented.

1. Resumo

OEC é um manifesto declarativo. Ele DEVE ser compilado para artefatos executáveis.

O manifesto NÃO DEVE ser interpretado de forma solta por cada serviço. O runtime DEVE gerar bindings consistentes para todos os canais.

2. Artefatos gerados

A partir de um manifesto OEC, o compilador PODE gerar:

REST route table
WebSocket handlers
gRPC proto/service bindings
MCP tools
OpenAPI projection
agent routing table
lease automaton
observability streams
test scenarios
security policies
semantic receipts

3. Binding de agente

Cada entidade DEVE ser vinculada a um agente responsável.

Exemplo:

User -(has_channel)-> User.OpenEntityChannels
User.OpenEntityChannels -(binds)-> UserDomainAgent
UserDomainAgent -(executes)-> UserBehavior
UserBehavior -(emits)-> UserSemanticReceipt

O canal não executa regra de negócio. O canal apenas recebe, valida o envelope, resolve identidade e encaminha para o agente correto.

4. Pipeline canônico

Manifest
  -> Validate Shape
  -> Resolve Entity Schema
  -> Compile Channels
  -> Compile Route Hash Policy
  -> Compile Lease Automaton
  -> Bind Entity Agent
  -> Bind Observability
  -> Generate Tests
  -> Start Runtime

5. Fluxo de execução

Request
  -> Channel Adapter
  -> Header Guard
  -> Route Hash Resolver
  -> Lease Guard
  -> Body Mode Decoder
  -> Intent Envelope Parser
  -> Entity Resolver
  -> Agent Dispatcher
  -> Behavior Executor
  -> Semantic Receipt Emitter
  -> Response Identity Guard
  -> Transport Response

6. Proibição de bypass

Nenhum módulo interno DEVE chamar diretamente:

database
entity memory
domain function
agent mailbox
event store
projection updater

se essa chamada representar comunicação externa com a entidade.

Comunicação com entidade DEVE atravessar:

OpenEntityChannels -> EntityAgent -> Behavior

7. Testes de conformidade

Um runtime OEC é conforme se passar nos seguintes testes:

manifest_requires_protocol_version_defaults_entities
entity_requires_schemaRef_idField_canonicalLabel_channels
unknown_manifest_fields_are_rejected
response_always_returns_id_and_canonicalLabel
ui_identity_uses_canonicalLabel
system_identity_uses_id
route_hash_never_exposes_apiKey
expired_lease_cannot_be_reused
destroyed_lease_zeroizes_secret_material
rawPayload_does_not_cross_domain_without_envelope
mcp_channel_is_internal_only
disabled_channels_generate_no_handlers
observability_ui_and_agents_are_separated


---

Manifesto canônico inicial

protocol: EntityCommunicationProtocol
version: 0.1.0

defaults:
  enabled: true
  body: payloadEnvelope

  requiredHeaders:
    - X-OEC-Trace-Id
    - X-OEC-Route-Hash
    - X-OEC-Agent-Id

  idleTtlMs: 300000

  responseIdentity:
    alwaysReturn:
      - id
      - canonicalLabel
    uiUses: canonicalLabel
    systemUses: id

  hashing:
    algorithm: hmacSha256
    secretRef: vault://oec/route-hash-secret
    input:
      - apiKey
      - entityName
      - entityId

  observability:
    enabled: true
    ui:
      path: /oec/observe/ui
      stream: sse
    agents:
      path: /oec/observe/agents
      stream: ndjson

  lease:
    mode: linearAutoDestroy
    idleTtlMs: 300000
    destroyOnExpire: true
    zeroizeSecrets: true

entities:
  User:
    schemaRef: ./entities/User/User.um
    idField: id
    canonicalLabel: name

    channels:
      rest:
        enabled: true
        port: 8080
        base: /oec/user
        routes:
          - name: create
            method: POST
            body: payloadEnvelope

          - name: get
            method: GET
            body: entitySchema

          - name: update
            method: PATCH
            body: payloadEnvelope

          - name: observe
            method: GET
            stream: sse

      websocket:
        enabled: true
        port: 8081
        base: /oec/ws/user

      grpc:
        enabled: true
        port: 9090
        service: UserEntityChannelService

      mcp:
        enabled: true
        visibility: internal
        name: user.entity.channel


---

Definição final curta

OpenEntityChannels é o contrato canônico que transforma uma entidade em um alvo comunicável, seguro, observável e agent-oriented.

A entidade não expõe “endpoints soltos”. Ela expõe canais semanticamente vinculados.

A regra central é:

Entity communication is not transport-first.
Entity communication is behavior-first, identity-preserving, lease-bound and agent-routed.

Ou, no vocabulário do seu framework:

ExternalCaller
  -(opens)-> OpenEntityChannels
  -(sends)-> IntentEnvelope
  -(targets)-> Entity
  -(routes_to)-> EntityAgent
  -(executes)-> QuarkBehavior
  -(emits)-> SemanticReceipt

Isso faz do OpenEntityChannels a fronteira canônica entre mundo externo, UI, agentes, transportes e comportamentos internos da entidade.
