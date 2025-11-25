# Guia Completo de Migração do n8n

Este guia detalha como transferir workflows, credenciais e outros dados entre instâncias do n8n.

---

## Sumário

1. [Visão Geral](#1-visão-geral)
2. [Aviso Importante: Compatibilidade de Versões](#2-aviso-importante-compatibilidade-de-versões)
3. [Pré-requisitos](#3-pré-requisitos)
4. [Migração de Workflows](#4-migração-de-workflows)
5. [Migração de Credenciais](#5-migração-de-credenciais)
6. [Migração de Variáveis](#6-migração-de-variáveis)
7. [Migração de Tags](#7-migração-de-tags)
8. [Migração Completa (Todas as Entidades)](#8-migração-completa-todas-as-entidades)
9. [Migração via Interface Web](#9-migração-via-interface-web)
10. [Troubleshooting](#10-troubleshooting)
11. [Checklist de Migração](#11-checklist-de-migração)

---

## 1. Visão Geral

### O que pode ser migrado?

| Componente | Método CLI | Método UI | Observações |
|------------|------------|-----------|-------------|
| Workflows | ✅ Sim | ✅ Sim | Exporta nodes, conexões, configurações |
| Credenciais | ✅ Sim | ❌ Não | Requer mesmo encryption key ou `--decrypted` |
| Variáveis | ✅ Sim | ✅ Sim (manual) | Variáveis de ambiente do n8n |
| Tags | ✅ Sim | ❌ Não | Tags de workflows |
| Execuções | ✅ Sim | ❌ Não | Histórico de execuções (opcional) |
| Usuários | ✅ Sim | ❌ Não | Somente via migração completa |
| Projetos | ✅ Sim | ❌ Não | Somente via migração completa |

### Métodos de Migração Disponíveis

```
┌─────────────────────────────────────────────────────────────┐
│                 MÉTODOS DE MIGRAÇÃO                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. CLI (Linha de Comando)                                  │
│     ├── export:workflow / import:workflow                   │
│     ├── export:credentials / import:credentials             │
│     └── export:entities / import:entities (completo)        │
│                                                             │
│  2. Interface Web (UI)                                      │
│     ├── Download/Upload de workflows (JSON)                 │
│     └── Criação manual de credenciais                       │
│                                                             │
│  3. API REST                                                │
│     ├── GET/POST /api/v1/workflows                          │
│     ├── GET/POST /api/v1/credentials                        │
│     └── GET/POST /api/v1/variables                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Aviso Importante: Compatibilidade de Versões

### ⚠️ ATENÇÃO: Seu Caso Específico

Baseado nos dados fornecidos:

- **n8n de Origem**: `typeVersion: 3` (versão MAIS NOVA)
- **n8n de Destino**: `typeVersion: 2.2` (versão MAIS ANTIGA)

**Problema identificado**: Você está tentando migrar de uma versão mais NOVA para uma versão mais ANTIGA. Isso pode causar incompatibilidades!

### Recomendações

1. **Opção Ideal**: Atualize o n8n de destino para a mesma versão (ou superior) do n8n de origem
2. **Se não for possível atualizar**: Será necessário ajustar manualmente os workflows após a importação

### Verificando Versões

```bash
# No n8n de origem
n8n --version

# No n8n de destino
n8n --version
```

### Tabela de Compatibilidade de Nodes

Quando nodes têm `typeVersion` diferente, podem ocorrer:

| Situação | Resultado |
|----------|-----------|
| Origem < Destino | ✅ Geralmente funciona (retrocompatibilidade) |
| Origem = Destino | ✅ Funciona perfeitamente |
| Origem > Destino | ⚠️ Pode falhar ou comportar-se diferente |

---

## 3. Pré-requisitos

### 3.1 Acesso ao CLI do n8n

Você precisa de acesso ao terminal/shell onde o n8n está instalado.

**Docker:**
```bash
# Acessar o container
docker exec -it <container_name> /bin/sh

# Ou executar comandos diretamente
docker exec -it <container_name> n8n export:workflow --all
```

**Docker Compose:**
```bash
docker-compose exec n8n n8n export:workflow --all
```

**Instalação Local (npm/pnpm):**
```bash
n8n export:workflow --all
```

### 3.2 Encryption Key (Para Credenciais)

As credenciais do n8n são criptografadas. Para migrar:

**Opção A - Usar a mesma chave de criptografia:**
```bash
# Verifique/exporte a chave do n8n de origem
cat ~/.n8n/config  # ou verifique N8N_ENCRYPTION_KEY

# Configure a mesma chave no destino ANTES de importar
export N8N_ENCRYPTION_KEY="sua-chave-aqui"
```

**Opção B - Exportar descriptografado (recomendado para migrações entre chaves diferentes):**
```bash
n8n export:credentials --all --decrypted --output=credentials.json
```

### 3.3 Permissões e Usuários

Se você usa múltiplos usuários/projetos, anote:
- IDs dos usuários que devem possuir os workflows
- IDs dos projetos onde os itens devem ser importados

---

## 4. Migração de Workflows

### 4.1 Exportação via CLI

#### Exportar Todos os Workflows

```bash
# Exportar todos em um único arquivo
n8n export:workflow --all --output=workflows.json

# Exportar em arquivos separados (recomendado para backup)
n8n export:workflow --backup --output=./backup/workflows/
```

#### Exportar Workflow Específico

```bash
# Por ID
n8n export:workflow --id=<workflow-id> --output=workflow.json

# Exemplo
n8n export:workflow --id=abc123 --output=meu-workflow.json
```

### 4.2 Importação via CLI

#### Importar de Arquivo Único

```bash
n8n import:workflow --input=workflows.json
```

#### Importar de Arquivos Separados

```bash
n8n import:workflow --separate --input=./backup/workflows/
```

#### Importar com Atribuição de Proprietário

```bash
# Atribuir a um usuário específico
n8n import:workflow --input=workflows.json --userId=<user-id>

# Atribuir a um projeto específico
n8n import:workflow --input=workflows.json --projectId=<project-id>
```

### 4.3 Exportação via Interface Web

1. Abra o workflow desejado no editor
2. Clique no menu `...` (três pontos) no canto superior direito
3. Selecione **"Download"**
4. O arquivo JSON será baixado

### 4.4 Importação via Interface Web

1. Na página de workflows, clique em **"Add workflow"**
2. Selecione **"Import from file"**
3. Escolha o arquivo JSON exportado
4. Revise e salve o workflow

### 4.5 Estrutura do Arquivo de Workflow

```json
{
  "name": "Meu Workflow",
  "nodes": [
    {
      "parameters": { ... },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3,
      "position": [1760, 1392],
      "id": "bde50505-6cfa-49eb-be12-897a3de7c753",
      "name": "AI Agent2"
    }
  ],
  "connections": { ... },
  "settings": { ... },
  "staticData": null,
  "meta": {
    "instanceId": "f63c904c34df41db51eeb9def9d59e1f8f9fdaf0826ce4ccc3495b6d4dc4d765"
  }
}
```

**Campos importantes:**
- `typeVersion`: Versão do node (pode causar incompatibilidade)
- `instanceId`: ID único da instância (será ignorado na importação)
- `id`: IDs dos nodes (novos IDs serão gerados se não fornecidos)

---

## 5. Migração de Credenciais

### ⚠️ Aviso de Segurança

As credenciais contêm dados sensíveis (API keys, senhas, tokens). Tome cuidado ao:
- Armazenar arquivos de exportação
- Transferir entre servidores
- Usar a flag `--decrypted`

### 5.1 Exportação via CLI

#### Exportar Criptografado (Requer mesma chave)

```bash
# Todas as credenciais
n8n export:credentials --all --output=credentials.json

# Credencial específica
n8n export:credentials --id=<credential-id> --output=credential.json

# Backup (arquivos separados)
n8n export:credentials --backup --output=./backup/credentials/
```

#### Exportar Descriptografado (Para diferentes chaves de criptografia)

```bash
n8n export:credentials --all --decrypted --output=credentials_plain.json
```

**IMPORTANTE**: Credenciais descriptografadas estarão em texto puro. Delete o arquivo após a importação!

### 5.2 Importação via CLI

```bash
# De arquivo único
n8n import:credentials --input=credentials.json

# De arquivos separados
n8n import:credentials --separate --input=./backup/credentials/

# Com atribuição de proprietário
n8n import:credentials --input=credentials.json --userId=<user-id>
n8n import:credentials --input=credentials.json --projectId=<project-id>
```

### 5.3 Migração Manual de Credenciais (Via UI)

Se a exportação CLI não for possível, crie as credenciais manualmente:

1. No n8n de origem, abra cada credencial e anote:
   - Tipo de credencial
   - Todos os campos configurados
   - Valores (API keys, tokens, etc.)

2. No n8n de destino:
   - Vá em **Settings** > **Credentials**
   - Clique em **"Add Credential"**
   - Selecione o mesmo tipo
   - Preencha os campos

### 5.4 Reconectando Credenciais nos Workflows

Após importar workflows, as credenciais precisam ser reconectadas:

1. Abra cada workflow importado
2. Clique em cada node que usa credenciais
3. No campo de credenciais, selecione a credencial correspondente
4. Salve o workflow

---

## 6. Migração de Variáveis

### 6.1 Via CLI

As variáveis são migradas junto com a migração completa de entidades:

```bash
# Exportar todas as entidades (inclui variáveis)
n8n export:entities --outputDir=./backup/

# Importar
n8n import:entities --inputDir=./backup/
```

### 6.2 Via API

```bash
# Listar variáveis (origem)
curl -X GET "https://seu-n8n-origem.com/api/v1/variables" \
  -H "X-N8N-API-KEY: sua-api-key"

# Criar variável (destino)
curl -X POST "https://seu-n8n-destino.com/api/v1/variables" \
  -H "X-N8N-API-KEY: sua-api-key" \
  -H "Content-Type: application/json" \
  -d '{"key": "MINHA_VAR", "value": "meu_valor"}'
```

### 6.3 Via Interface Web

1. **No n8n de origem:**
   - Vá em **Settings** > **Variables**
   - Anote todas as variáveis (key e value)

2. **No n8n de destino:**
   - Vá em **Settings** > **Variables**
   - Clique em **"Add Variable"**
   - Preencha key e value para cada variável

---

## 7. Migração de Tags

### 7.1 Via CLI (Migração Completa)

Tags são incluídas na migração completa de entidades:

```bash
n8n export:entities --outputDir=./backup/
n8n import:entities --inputDir=./backup/
```

### 7.2 Via Script Manual

Se precisar migrar apenas tags, use a API:

```bash
# Listar tags (origem)
curl -X GET "https://seu-n8n-origem.com/api/v1/tags" \
  -H "X-N8N-API-KEY: sua-api-key"

# Criar tag (destino)
curl -X POST "https://seu-n8n-destino.com/api/v1/tags" \
  -H "X-N8N-API-KEY: sua-api-key" \
  -H "Content-Type: application/json" \
  -d '{"name": "minha-tag"}'
```

---

## 8. Migração Completa (Todas as Entidades)

### ⚠️ Aviso: Feature em Desenvolvimento

A migração completa de entidades (`export:entities` / `import:entities`) é uma funcionalidade avançada que migra TODAS as tabelas do banco de dados.

### 8.1 O que é migrado

- Workflows
- Credenciais
- Variáveis
- Tags e mapeamentos
- Usuários e projetos
- Webhooks
- API keys
- Configurações
- Relacionamentos (SharedWorkflow, SharedCredentials)

### 8.2 O que NÃO é migrado por padrão

- Histórico de execuções (muito grande)
- Anotações de execução
- Metadados de execução

### 8.3 Requisitos

1. **Mesmo tipo de banco de dados**: Não é possível migrar de SQLite para PostgreSQL
2. **Versões compatíveis**: O n8n de destino deve ter o mesmo schema de banco
3. **Chave de criptografia**: Pode usar chave customizada

### 8.4 Exportação Completa

```bash
# Exportação básica
n8n export:entities --outputDir=./full_backup/

# Com histórico de execuções (cuidado: muito grande!)
n8n export:entities --outputDir=./full_backup/ --includeExecutionHistoryDataTables=true

# Com chave de criptografia customizada
n8n export:entities --outputDir=./full_backup/ --keyFile=/path/to/key.txt
```

### 8.5 Importação Completa

```bash
# Importação básica
n8n import:entities --inputDir=./full_backup/

# Limpar tabelas antes de importar
n8n import:entities --inputDir=./full_backup/ --truncateTables

# Com chave de criptografia customizada
n8n import:entities --inputDir=./full_backup/ --keyFile=/path/to/key.txt
```

### 8.6 Fluxo de Migração Completa

```
┌─────────────────────────────────────────────────────────────┐
│              FLUXO DE MIGRAÇÃO COMPLETA                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  n8n ORIGEM                                                 │
│  ┌─────────────────────────────────────┐                   │
│  │ 1. Parar o n8n                      │                   │
│  │ 2. Fazer backup do banco            │                   │
│  │ 3. Executar export:entities         │                   │
│  │ 4. Transferir arquivos              │                   │
│  └─────────────────────────────────────┘                   │
│                      │                                      │
│                      ▼                                      │
│  n8n DESTINO                                                │
│  ┌─────────────────────────────────────┐                   │
│  │ 1. Parar o n8n                      │                   │
│  │ 2. Fazer backup do banco (se tiver) │                   │
│  │ 3. Executar import:entities         │                   │
│  │ 4. Verificar migração               │                   │
│  │ 5. Iniciar o n8n                    │                   │
│  └─────────────────────────────────────┘                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 9. Migração via Interface Web

### 9.1 Exportar Workflow Único

1. Abra o workflow no editor
2. Menu `...` > **Download**
3. Arquivo JSON será baixado

### 9.2 Exportar Todos os Workflows (Método Manual)

1. Vá para a lista de workflows
2. Exporte cada workflow individualmente
3. Agrupe os arquivos JSON em uma pasta

### 9.3 Importar Workflows

1. Clique em **"Add workflow"** > **"Import from file"**
2. Selecione o arquivo JSON
3. Revise os nodes e conexões
4. Reconecte as credenciais
5. Salve e ative o workflow

### 9.4 Copiar/Colar Workflows

Método alternativo rápido:

1. No n8n de origem, abra o workflow
2. Selecione todos os nodes (`Ctrl+A` / `Cmd+A`)
3. Copie (`Ctrl+C` / `Cmd+C`)
4. No n8n de destino, crie novo workflow
5. Cole (`Ctrl+V` / `Cmd+V`)
6. Reconecte credenciais e salve

---

## 10. Troubleshooting

### 10.1 Erro: "Invalid workflow structure"

**Causa**: O arquivo JSON está malformado ou incompleto.

**Solução**:
```bash
# Validar JSON
cat workflow.json | python -m json.tool

# Verificar estrutura mínima requerida
# O arquivo deve ter: nodes, connections
```

### 10.2 Erro: "Credentials could not be decrypted"

**Causa**: Chave de criptografia diferente entre origem e destino.

**Solução**:
```bash
# Exportar descriptografado
n8n export:credentials --all --decrypted --output=credentials_plain.json

# Importar no destino
n8n import:credentials --input=credentials_plain.json
```

### 10.3 Erro: "Unknown node type"

**Causa**: Node não existe na versão de destino (community node ou versão diferente).

**Solução**:
1. Instale os nodes comunitários necessários:
   ```bash
   n8n community-nodes install n8n-nodes-package-name
   ```
2. Ou atualize o n8n de destino para versão compatível

### 10.4 Erro: "Migration validation failed"

**Causa**: Versões de schema do banco incompatíveis.

**Solução**:
1. Verifique as versões do n8n em ambas as instâncias
2. Atualize o n8n de destino para a mesma versão
3. Execute as migrações pendentes:
   ```bash
   n8n db:migrate
   ```

### 10.5 Workflows importados mas nodes mostram erro

**Causa**: `typeVersion` do node é mais nova que a versão suportada.

**Solução Manual**:
1. Exporte o workflow como JSON
2. Edite o arquivo e ajuste `typeVersion` para versão compatível:
   ```json
   // Antes (origem)
   "typeVersion": 3

   // Depois (para destino)
   "typeVersion": 2.2
   ```
3. Reimporte o workflow
4. **ATENÇÃO**: Pode haver perda de funcionalidades ou comportamento diferente!

### 10.6 Credenciais não aparecem nos workflows

**Causa**: As credenciais não foram vinculadas ao projeto/usuário correto.

**Solução**:
```bash
# Reimportar com atribuição correta
n8n import:credentials --input=credentials.json --projectId=<project-id>
```

Ou reconecte manualmente via UI.

---

## 11. Checklist de Migração

### Antes da Migração

- [ ] Verificar versões do n8n (origem e destino)
- [ ] Fazer backup do banco de dados de ambas as instâncias
- [ ] Identificar nodes comunitários utilizados
- [ ] Documentar variáveis de ambiente configuradas
- [ ] Obter chave de criptografia (`N8N_ENCRYPTION_KEY`)
- [ ] Parar workflows ativos que não devem executar durante migração

### Exportação (n8n de Origem)

- [ ] Exportar todos os workflows
  ```bash
  n8n export:workflow --backup --output=./backup/workflows/
  ```
- [ ] Exportar todas as credenciais
  ```bash
  n8n export:credentials --backup --decrypted --output=./backup/credentials/
  ```
- [ ] Documentar/exportar variáveis
- [ ] Documentar/exportar tags
- [ ] Transferir arquivos para o servidor de destino

### Importação (n8n de Destino)

- [ ] Importar credenciais PRIMEIRO
  ```bash
  n8n import:credentials --separate --input=./backup/credentials/
  ```
- [ ] Importar workflows
  ```bash
  n8n import:workflow --separate --input=./backup/workflows/
  ```
- [ ] Criar variáveis necessárias
- [ ] Criar tags necessárias

### Após a Migração

- [ ] Verificar se todos os workflows foram importados
- [ ] Reconectar credenciais nos workflows (se necessário)
- [ ] Testar cada workflow crítico manualmente
- [ ] Verificar webhooks e triggers
- [ ] Ativar workflows que devem estar ativos
- [ ] Monitorar execuções por 24-48 horas
- [ ] Deletar arquivos de exportação descriptografados

---

## Apêndice A: Comandos de Referência Rápida

```bash
# === WORKFLOWS ===
# Exportar todos
n8n export:workflow --all --output=workflows.json

# Exportar backup (arquivos separados)
n8n export:workflow --backup --output=./backup/workflows/

# Importar
n8n import:workflow --input=workflows.json
n8n import:workflow --separate --input=./backup/workflows/

# === CREDENCIAIS ===
# Exportar criptografado
n8n export:credentials --all --output=credentials.json

# Exportar descriptografado (para migração)
n8n export:credentials --all --decrypted --output=credentials_plain.json

# Importar
n8n import:credentials --input=credentials.json
n8n import:credentials --separate --input=./backup/credentials/

# === ENTIDADES (COMPLETO) ===
# Exportar tudo
n8n export:entities --outputDir=./full_backup/

# Importar tudo (limpa tabelas)
n8n import:entities --inputDir=./full_backup/ --truncateTables

# === UTILITÁRIOS ===
# Verificar versão
n8n --version

# Executar migrações de banco
n8n db:migrate
```

---

## Apêndice B: Estrutura de Arquivos de Backup

```
backup/
├── workflows/
│   ├── workflow_1.json
│   ├── workflow_2.json
│   └── ...
├── credentials/
│   ├── credential_1.json
│   ├── credential_2.json
│   └── ...
└── entities/           # Se usar export:entities
    ├── entities.zip
    └── key.txt         # Se usar --keyFile
```

---

## Apêndice C: Ambiente Docker - Exemplos

### Docker

```bash
# Exportar workflows
docker exec -it n8n-container n8n export:workflow --backup --output=/data/backup/workflows/

# Copiar backup para host
docker cp n8n-container:/data/backup ./backup-local

# Importar no destino
docker cp ./backup-local n8n-destino:/data/backup
docker exec -it n8n-destino n8n import:workflow --separate --input=/data/backup/workflows/
```

### Docker Compose

```yaml
# Montar volume para backup
services:
  n8n:
    volumes:
      - ./backup:/backup
```

```bash
# Exportar
docker-compose exec n8n n8n export:workflow --backup --output=/backup/workflows/

# Importar
docker-compose exec n8n n8n import:workflow --separate --input=/backup/workflows/
```

---

## Conclusão

A migração entre instâncias do n8n pode ser simples (via UI para poucos workflows) ou complexa (migração completa via CLI). O mais importante é:

1. **Garantir compatibilidade de versões** - Idealmente, atualize o n8n de destino
2. **Fazer backups** - Sempre tenha um backup antes de qualquer migração
3. **Testar** - Valide cada workflow após a migração
4. **Segurança** - Delete arquivos descriptografados após uso

Para seu caso específico (origem v3, destino v2.2), recomendo fortemente **atualizar o n8n de destino** antes de migrar, evitando assim problemas de incompatibilidade com os nodes mais novos.
