# Relatório TP3 - GitHub Actions

Este documento serve como base para o relatório em PDF. Preencha as seções de "Evidência" com os prints e links solicitados.

## Parte 1: Workflows Básicos

### 1. Hello World (`hello.yml`)
- **Descrição**: Workflow que roda em qualquer push e exibe "Hello CI/CD".
- **Evidência**:
  - ![Log de Execução Hello](evidencias/hello.png)
  - [[link para a execução no GitHub](https://github.com/n4y4nd4/TP3_Gloria/actions/runs/19806468667/job/56741355292)]

### 2. Tests (`tests.yml`)
- **Descrição**: Workflow disparado em pull_request que faz checkout e roda testes simulados.
- **Evidência**:
  - ![Log de Execução Tests](evidencias/tests.png)
  - [[link para a execução no GitHub](https://github.com/n4y4nd4/TP3_Gloria/pull/new/feature/test-pr)]

### 3. Gradle CI (`gradle-ci.yml`)
- **Descrição**: Workflow para build Java/Gradle na branch main.
- **Evidência**:
  - ![Log de Execução Gradle](evidencias/gradle.png)
  - [[link para a execução no GitHub](https://github.com/n4y4nd4/TP3_Gloria/actions/runs/19833410934/job/56824815371)]

---

## Parte 2: Runners, Variáveis e Segurança

### 1. Env Demo (`env-demo.yml`)
- **Descrição**: Uso de variável de ambiente `DEPLOY_ENV`.
- **Evidência**:
  - ![Log de Execução Env Demo](evidencias/env.png)
  - [[link para a execução no GitHub](https://github.com/n4y4nd4/TP3_Gloria/actions/runs/19833410907/job/56824815267)]

### 2. Secret Demo (`secret-demo.yml`)
- **Descrição**: Uso de secrets (`API_KEY`).
- **Evidência**:
  - ![Log de Execução Secret Demo](evidencias/secret.png)
  - [[link para a execução no GitHub](https://github.com/n4y4nd4/TP3_Gloria/actions/runs/19833410908/job/56826147271)]

### 3. Diferença entre Runners Hospedados e Auto-hospedados

**Runners Hospedados pelo GitHub (GitHub-hosted runners):**
- **Vantagens**:
  - Manutenção zero: O GitHub cuida das atualizações, segurança e infraestrutura.
  - Ambiente limpo: Cada job roda em uma máquina virtual nova.
  - Facilidade de configuração: Basta especificar `runs-on: ubuntu-latest` (ou windows/macos).
- **Desvantagens**:
  - Custo: Pode ser mais caro para grandes volumes de uso (após os minutos gratuitos).
  - Hardware fixo: As especificações de CPU/RAM são limitadas aos tipos oferecidos.
  - Ferramentas pré-instaladas: Pode ser necessário instalar ferramentas específicas a cada execução, aumentando o tempo de build.

**Runners Auto-hospedados (Self-hosted runners):**
- **Vantagens**:
  - Customização: Você pode instalar qualquer software ou dependência necessária permanentemente.
  - Hardware flexível: Pode rodar em máquinas muito potentes (ou específicas, como GPUs) da sua própria infraestrutura.
  - Custo: Não consome os minutos do GitHub Actions (mas você paga pela sua própria infraestrutura).
  - Acesso à rede interna: Pode acessar recursos dentro da sua VPN ou rede privada.
- **Desvantagens**:
  - Manutenção: Você é responsável por atualizar o sistema operacional, o runner agent e garantir a segurança.
  - Segurança: Cuidado redobrado em repositórios públicos, pois forks maliciosos podem rodar código na sua infraestrutura.
  - Não é efêmero por padrão: O ambiente pode ficar "sujo" entre execuções se não for bem gerenciado (ex: containers).

---

## Parte 3: Deploys e Estratégias

### 1. Release Deploy (`release-deploy.yml`)
- **Descrição**: Disparado ao publicar uma release.
- **Evidência**:
 - ![Log de Execução Release Deploy](evidencias/release.png)
 - [[link para a execução no GitHub](https://github.com/n4y4nd4/TP3_Gloria/actions/runs/19833991376/job/56826729209)]

### 2. Matrix Strategy (`matrix-java.yml`)
- **Descrição**: Roda em Java 11 e 17.
- **Evidência**:
 - ![Log de Execução Matrix Strategy](evidencias/matrix.png)
 - [[link para a execução no GitHub](https://github.com/n4y4nd4/TP3_Gloria/actions/runs/19833991235)]

### 3. Blue-Green vs Rolling Update

**Blue-Green Deployment:**
- **Conceito**: Mantém dois ambientes de produção idênticos: Blue (versão atual, recebendo tráfego) e Green (nova versão). O deploy é feito no Green. Após testes, o tráfego é chaveado do Blue para o Green.
- **Vantagens**: Rollback instantâneo (basta voltar o tráfego para o Blue); Teste em produção sem afetar usuários.
- **Cenário Adequado**: Aplicações críticas onde o tempo de inatividade deve ser zero e o risco de falha na nova versão é alto. Ex: E-commerce em Black Friday, Sistemas Bancários.

**Rolling Update:**
- **Conceito**: Atualiza as instâncias da aplicação gradualmente. Ex: Se tem 10 servidores, atualiza 2 de cada vez.
- **Vantagens**: Não requer o dobro de infraestrutura (como no Blue-Green); Atualização gradual permite monitorar erros com impacto reduzido.
- **Cenário Adequado**: Aplicações em containers (Kubernetes), microsserviços com muitas réplicas, onde a infraestrutura elástica facilita a substituição gradual.

---

## Parte 4: Monitoramento e Logs

### 1. Badge de Status
- **Evidência**:
  - ![Badge de Status](evidencias/badge.png)
  - [https://github.com/n4y4nd4/TP3_Gloria]

### 2. Logs de Debug
- **Instrução**: Para ativar logs de debug, defina a secret `ACTIONS_STEP_DEBUG` como `true` no repositório.
- **Evidência**:
  - [print de uma linha de debug (geralmente prefixada com `##[debug]`)]

### 3. Mascarar Dados Sensíveis
- **Explicação**: O GitHub Actions mascara automaticamente secrets conhecidas. Para mascarar outros dados dinamicamente via script, usa-se o comando de workflow `::add-mask::valor`.
- **Exemplo**: `echo "::add-mask::MinhaSenhaSecreta"` fará com que "MinhaSenhaSecreta" apareça como `***` nos logs subsequentes.

---

## Parte 5: Questão Integrada

### Deploy Completo (`deploy.yml`)
- **Descrição**: Workflow complexo com múltiplos ambientes.
- **Evidência**:
  - [prints das etapas de dev, staging e prod]
  - [link para a execução no GitHub]
