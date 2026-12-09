# Link'n See

![Símbolo do Link’n See](public/brand/icon-linknsee.svg)

Encurtador de URLs que permite criar links curtos sem login. Na primeira versão, quem cria links com uma conta pode acompanhar os acessos aos próprios links e comparar o desempenho de diferentes canais de divulgação.

**Domínio previsto** — `linknsee.com`.

**Status** — Base do Next.js inicializada. O encurtamento, a autenticação e o analytics estão planejados.

Veja o [guia de identidade visual](docs/design/identity.md) e o [protótipo interativo no Figma](https://www.figma.com/proto/VmDkBOeV2QB2V2eIGHRRfP/Link-n-See?node-id=19-46&scaling=scale-down).

## Execução local

Use Node.js 24 LTS e npm. Na raiz do repositório, instale as dependências e inicie o servidor de desenvolvimento.

```bash
npm ci
npm run dev
```

Abra [localhost:3000](http://localhost:3000). O servidor exibe a página inicial do Next.js nesta etapa.

| Comando         | Ação                                          |
| --------------- | --------------------------------------------- |
| `npm run lint`  | Verifica o código com Biome.                  |
| `npm run build` | Gera a compilação de produção.                |
| `npm start`     | Inicia a compilação de produção após o build. |

## Requisitos funcionais

| ID    | Requisito                                                                                                                                                                                                                                                 |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| RF-01 | Criar um link curto com ou sem login, validar a URL de destino e gerar um código único. Links criados sem login são públicos e não expiram por padrão.                                                                                                    |
| RF-02 | Redirecionar visitantes de um link ativo diretamente ao destino com HTTP `302`. Links bloqueados deixam de redirecionar.                                                                                                                                  |
| RF-03 | Entrar com Google via OpenID Connect (OIDC) ou com e-mail e senha. O cadastro por e-mail inclui verificação e recuperação de senha.                                                                                                                       |
| RF-04 | Manter a sessão, permitir sair e listar os links da própria conta.                                                                                                                                                                                        |
| RF-05 | Permitir ao titular criar variações com código curto, nome e descrição próprios. Todas compartilham o destino do link principal.                                                                                                                          |
| RF-06 | Registrar eventos de acesso para analytics apenas em links criados com login e classificar automações conhecidas, como geradores de prévias de links.                                                                                                     |
| RF-07 | Permitir que o titular consulte as estatísticas dos próprios links, com totais e séries por período, distribuições por navegador, dispositivo e sistema operacional, o consolidado do link principal e a comparação de acessos filtrados entre variações. |
| RF-08 | Receber denúncias, permitir o bloqueio de links abusivos e limitar o uso por conta e IP.                                                                                                                                                                  |
| RF-09 | Permitir a exclusão da conta e dos dados associados, revogar suas sessões e desativar seus códigos públicos.                                                                                                                                              |

### Autenticação

- **Google.** Login federado com OpenID Connect (OIDC).
- **E-mail e senha.** Cadastro com verificação do endereço de e-mail, armazenamento da senha como hash Argon2id e recuperação por link de uso único com expiração.

Os dois métodos usam o mesmo modelo de usuário, sessão e permissões. O login e a recuperação de senha têm limites de tentativas.

## Variações de links

Um link principal representa uma campanha. Cada variação tem código curto, nome e descrição próprios para identificar onde foi compartilhada e comparar o volume de acessos. Todas as variações compartilham o destino do link principal. Quando a edição da URL de destino estiver disponível, uma alteração no link principal valerá para todas as suas variações.

O exemplo abaixo usa códigos e números ilustrativos.

| Nome da variação        | Descrição          | Link curto                      |   Acessos |
| ----------------------- | ------------------ | ------------------------------- | --------: |
| Instagram               | Link na bio        | `https://linknsee.com/aB8xK29z` |     1.250 |
| LinkedIn                | Post de lançamento | `https://linknsee.com/xC92pL6q` |       820 |
| WhatsApp                | Grupo de clientes  | `https://linknsee.com/kP32mN7t` |       430 |
| **Total das variações** |                    |                                 | **2.500** |

O painel contabiliza acessos registrados no redirecionamento. O carregamento da página de destino fica fora dessa medição.

### Detecção básica de bots

Nos eventos de acesso dos links criados com login, o worker preencherá `automationStatus` com `automated` quando o `User-Agent` corresponder ao de um bot conhecido, como um gerador de prévias de links. Os demais eventos ficam como `undetermined`.

O painel mostrará o total de acessos registrados e quantos foram classificados como automatizados. A comparação entre variações usará os acessos filtrados, calculados subtraindo do total as automações detectadas. A classificação acontece durante o processamento assíncrono e serve apenas ao analytics.

## Arquitetura planejada

A arquitetura prevista usa uma aplicação modular em Next.js para a interface web, a API REST e o redirecionamento público. Os Route Handlers do App Router atendem as rotas da API e dos links curtos. O worker de analytics roda em um processo Node.js separado.

1. **Criação.** A API REST valida a URL e os limites de uso, gera um código Base62 aleatório de oito caracteres e grava o link no PostgreSQL. Uma restrição de unicidade permite gerar outro código em caso de colisão.
2. **Redirecionamento.** A API consulta o cache Redis pelo código curto. Em caso de ausência no cache, consulta o PostgreSQL e preenche o cache. Para links ativos, retorna HTTP `302` diretamente ao destino com `Cache-Control: no-store`. O link recém-criado deve estar disponível imediatamente.
3. **Analytics.** A API encaminha para a fila BullMQ somente eventos de acesso a links criados com login. Um worker deduplica os eventos, processa os metadados disponíveis e atualiza as agregações consultadas pelo painel. O redirecionamento deve continuar funcionando se a coleta de analytics falhar.

O modelo prevê `Links` para os registros principais e `ShortLinks` para os endereços públicos. Cada link principal tem um endereço curto padrão e pode ter variações. Os códigos são únicos em toda a plataforma e permanecem reservados após a exclusão.

### Armazenamento de analytics

O PostgreSQL armazena contas e links e mantém os eventos de acesso e as agregações em tabelas próprias. O worker grava os eventos e atualiza as agregações que o painel consulta.

O ClickHouse é a escolha para o banco dedicado de analytics na fase de escala. A migração será avaliada se, mesmo com consultas e agregações otimizadas, o p95 das consultas do painel atingir 2 s ou a carga analítica fizer o p95 do redirecionamento atingir 100 ms. Nessa fase, eventos e agregações passam para o ClickHouse. O PostgreSQL continua responsável por contas, links e variações.

### Stack prevista

| Camada                      | Tecnologias                                                 |
| --------------------------- | ----------------------------------------------------------- |
| Aplicação web               | Next.js com App Router, TypeScript, Tailwind CSS e Recharts |
| API REST e redirecionamento | Route Handlers do Next.js                                   |
| Acesso ao PostgreSQL        | Prisma                                                      |
| Dados operacionais          | PostgreSQL para contas, links e variações                   |
| Dados analíticos            | PostgreSQL inicialmente, ClickHouse dedicado para escalar   |
| Cache de redirecionamento   | Redis com Cache Aside                                       |
| Processamento assíncrono    | Worker Node.js com BullMQ e Redis                           |
| Identidade                  | Google OIDC ou e-mail e senha                               |
| Infraestrutura e qualidade  | Docker, GitHub Actions, k6, OpenTelemetry e Grafana         |

## Requisitos não funcionais

Os valores abaixo são metas de engenharia a validar em testes e produção.

| ID     | Categoria                             | Critério                                                                                                                                                                                                     |
| ------ | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| RNF-01 | Desempenho                            | p95 no servidor abaixo de 100 ms para redirecionar, 300 ms para criar links e 2 s para consultas de analytics.                                                                                               |
| RNF-02 | Consistência                          | O link fica disponível assim que sua criação é confirmada. As métricas têm consistência eventual e devem aparecer em até 60 s em condições normais. Reprocessar o mesmo evento não pode duplicar a contagem. |
| RNF-03 | Tolerância a falhas                   | Uma falha na coleta ou no processamento de analytics não impede o redirecionamento. Quando o cache estiver indisponível, consultar o PostgreSQL.                                                             |
| RNF-04 | Segurança                             | Usar HTTPS no tráfego externo, verificar a titularidade dos recursos no servidor e invalidar o cache quando um link for bloqueado.                                                                           |
| RNF-05 | Privacidade e retenção                | Minimizar os dados coletados, manter IPs brutos fora do analytics e reter eventos brutos por 90 dias inicialmente. A retenção dos eventos é independente da janela de consulta do painel.                    |
| RNF-06 | Durabilidade                          | Automatizar backups do PostgreSQL e validar a restauração antes da publicação.                                                                                                                               |
| RNF-07 | Observabilidade e testes              | Acompanhar latência, erros de redirecionamento, acertos do cache e atraso da fila. Testar criação, isolamento entre contas, bloqueio com cache preenchido e reprocessamento de eventos.                      |
| RNF-08 | Disponibilidade em arquitetura madura | 99,99% para redirecionamentos e 99,9% para painel e gerenciamento.                                                                                                                                           |

## Estimativas

### Esforço de desenvolvimento

Estimativa para uma pessoa, ajustada do planejamento inicial para incluir login por e-mail e senha e cache. A integração de anúncios fica fora do cálculo.

| Entrega                                                 | Esforço estimado |
| ------------------------------------------------------- | ---------------: |
| Setup e arquitetura                                     |           6–10 h |
| Encurtamento, redirecionamento e cache                  |          14–26 h |
| Google OIDC e login por e-mail e senha                  |          14–26 h |
| Gerenciamento de links e variações                      |          12–20 h |
| Processamento de eventos e classificação básica de bots |          18–32 h |
| Painel e gráficos                                       |          20–35 h |
| Segurança e prevenção de abuso                          |          10–20 h |
| Testes, infraestrutura e publicação                     |          14–25 h |
| Documentação                                            |           6–10 h |
| **Total**                                               |    **114–204 h** |

A 15 horas por semana, a faixa equivale a **8–14 semanas**. O prazo de publicação depende da disponibilidade dos serviços externos.

### Capacidade e custo

| Indicador                                       | Cenário inicial |
| ----------------------------------------------- | --------------: |
| URLs criadas por dia                            |           1.000 |
| Redirecionamentos por dia                       |         100.000 |
| Redirecionamentos por segundo, em média         |            1,16 |
| Redirecionamentos por segundo, no pico estimado |            11,6 |

O cenário assume 100 redirecionamentos por URL criada e pico de 10 vezes a média. A estimativa inclui todos os redirecionamentos. O volume da fila de analytics depende da parcela de acessos a links criados com login.

A referência preliminar de infraestrutura é **US$ 15–120 por mês** para hospedagem da aplicação e do worker, PostgreSQL, Redis e serviços auxiliares. A faixa vem do planejamento inicial e precisa ser validada com os provedores. Domínio, e-mails transacionais, impostos e alta disponibilidade ficam fora dessa estimativa.

## Fora do escopo inicial

Os itens abaixo ficam para avaliação após a primeira versão.

| Área           | Itens                                                                                                                                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Links anônimos | Vincular a uma conta links criados sem login, coletar seus eventos de acesso para analytics e consultar suas estatísticas.                                                                                                           |
| Gerenciamento  | Alias personalizado, expiração configurável, desativação pelo titular, edição de destino, busca, organização, QR Codes e domínios personalizados. Quando a edição de destino for implementada, a mudança afetará todas as variações. |
| Analytics      | Origem do tráfego, geolocalização, visitantes únicos estimados, exportação CSV e pontuação avançada de bots.                                                                                                                         |
| Monetização    | Anúncios na plataforma, anúncios durante o redirecionamento e planos pagos.                                                                                                                                                          |
| Arquitetura    | GraphQL, banco dedicado de analytics e serviço independente de redirecionamento. ClickHouse é a escolha para a fase de escala.                                                                                                       |

## Estrutura do repositório

```text
src/app/          # App Router e página inicial
public/           # Arquivos estáticos servidos pela aplicação
package.json      # Scripts e dependências
package-lock.json # Versões exatas das dependências
```

O worker de analytics e a infraestrutura local serão adicionados nas próximas etapas.

## Licença

O projeto adota a [licença MIT](LICENSE).
