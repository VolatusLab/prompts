# Auditoria de Segurança — Análise Completa do Projeto

Realize uma auditoria técnica de segurança neste projeto, examinando o código-fonte real, configurações, arquitetura, dependências e infraestrutura versionada.

O objetivo é identificar vulnerabilidades verificáveis, avaliar os mecanismos de proteção existentes, documentar os pontos fortes e fracos e produzir um relatório técnico em PDF, acompanhado de Issues do GitHub prontas para implementação das correções.

**Não presuma a stack, a arquitetura ou os mecanismos de segurança. Inspecione o projeto antes de definir a metodologia da auditoria. Não invente achados, evidências, caminhos, linhas ou resultados.**

---

# 1. DETECÇÃO DA STACK E MAPEAMENTO DA ARQUITETURA

Antes de iniciar a auditoria, identifique a stack real do projeto.

Examine, quando existentes:

- Linguagens de programação;
- Frameworks backend;
- Frameworks frontend;
- ORM e query builders;
- Banco de dados e mecanismos de acesso;
- Autenticação e gerenciamento de sessões;
- Autorização e controle de acesso;
- Arquitetura multi-tenant;
- Middleware e interceptadores;
- APIs REST, GraphQL e RPC;
- Server Actions;
- WebSockets;
- Filas, workers e tarefas agendadas;
- Armazenamento de arquivos;
- Funções e procedures do banco de dados;
- Configurações de infraestrutura;
- Docker e Docker Compose;
- CI/CD;
- Helm e Kubernetes;
- Terraform e outras ferramentas de IaC;
- Scripts de deploy e inicialização;
- Dependências relacionadas à segurança.

Identifique também a organização dos diretórios e os principais pontos de entrada do sistema.

Produza um breve inventário técnico contendo:

| Componente | Tecnologia identificada | Evidência |
|---|---|---|
| Backend | Detectar | Arquivo de configuração |
| Frontend | Detectar | Arquivo de configuração |
| Banco de dados | Detectar | Configuração/schema |
| ORM/query builder | Detectar | Dependências e implementação |
| Autenticação | Detectar | Implementação real |
| Autorização | Detectar | Middleware/policies |
| Infraestrutura | Detectar | Arquivos encontrados |
| Testes | Detectar | Framework e diretórios |

Não preencha tecnologias que não puderam ser identificadas. Registre como não identificadas.

**Adapte cada categoria da auditoria ao mecanismo efetivamente utilizado pelo projeto.** Não force padrões específicos de uma tecnologia sobre outra.

# 2. CATEGORIAS DA AUDITORIA

Investigue detalhadamente as cinco categorias abaixo.

## 2.1. BANCO SEM TRANCA — Isolamento de inquilino e proprietário

Investigue falhas de isolamento de dados entre usuários, empresas, organizações, workspaces, tenants ou outros limites de propriedade.

Primeiro, identifique qual é o mecanismo de isolamento efetivamente adotado:

- Row Level Security (RLS);
- Middleware de tenant;
- Filtros manuais por user_id;
- Filtros por tenant_id ou organization_id;
- Contexto de sessão;
- Policies do banco de dados;
- Views ou funções com controle de acesso;
- Combinação de mecanismos.

Adapte a inspeção à arquitetura encontrada.

Em aplicações com Supabase, examine especialmente:

- Tabelas sem RLS quando ela for necessária;
- Policies inexistentes, permissivas ou incorretas;
- Policies aplicadas somente a determinadas operações;
- Diferenças entre SELECT, INSERT, UPDATE e DELETE;
- Uso inadequado de auth.uid();
- Uso incorreto de permissões anon, authenticated e service_role;
- Funções SECURITY DEFINER sem controles adequados;
- Views que contornem ou enfraqueçam o isolamento;
- Funções RPC que permitam acessar dados de outros tenants;
- Storage policies e acesso a arquivos;
- Operações que utilizem service_role sem autorização equivalente;
- Relações entre tabelas que permitam acessar registros de outro tenant.

Em APIs próprias, examine:

- Queries de listagem;
- Buscas por identificador;
- Filtros e pesquisas;
- Relatórios;
- Agregações;
- Exportações;
- Dashboards;
- Consultas em lote;
- Operações de leitura e escrita;
- Queries construídas dinamicamente;
- Acesso por relacionamentos entre tabelas.

Verifique se todas as operações respeitam o limite de propriedade do usuário autenticado.

Não basta encontrar um filtro em uma query. Verifique se ele é obrigatório, não pode ser contornado pelo cliente e utiliza a identidade autenticada obtida de uma fonte confiável.

Investigue também caminhos alternativos de acesso que possam contornar o mecanismo principal de isolamento.

## 2.2. PERMISSÃO DEFINIDA NO NAVEGADOR — Autorização exclusivamente no frontend

Investigue operações privilegiadas cuja disponibilidade seja controlada apenas pelo frontend.

Procure controles como:

- isAdmin;
- canEdit;
- canDelete;
- isOwner;
- isManager;
- role;
- permissions;
- hasPermission;
- Componentes protegidos;
- Rotas condicionadas a papéis;
- Menus e botões ocultos;
- Guards de navegação;
- Verificações locais de permissões.

Para cada gate relevante encontrado no frontend, identifique a operação correspondente no backend.

Cruze os controles e verifique se o servidor realiza a autorização equivalente.

Examine especialmente:

- Gestão de usuários;
- Administração de empresas;
- Configurações;
- Alteração de permissões;
- Convites;
- Exclusões;
- Operações financeiras;
- Alterações de dados;
- Acesso a relatórios;
- Exportações;
- Operações administrativas;
- Alterações de papéis;
- Ações privilegiadas por Server Actions e APIs.

Verifique todas as rotas sensíveis.

Não considere uma operação protegida apenas porque o frontend não apresenta o botão ou a funcionalidade para determinado perfil.

O servidor deve validar a identidade, o papel, a permissão e, quando aplicável, a propriedade do recurso em cada ponto de entrada.

Verifique também se os dados utilizados para determinar privilégios são confiáveis e não podem ser definidos ou manipulados pelo próprio cliente.

## 2.3. IDOR — Insecure Direct Object Reference

Investigue sistematicamente todos os pontos de entrada que consultam, alteram, excluem ou executam ações sobre objetos identificados por valores fornecidos pelo cliente.

Considere identificadores recebidos em:

- Path parameters;
- Query parameters;
- Request body;
- Headers;
- Server Actions;
- RPC;
- GraphQL;
- WebSockets;
- Operações de download e armazenamento;
- Outras interfaces de acesso identificadas na arquitetura.

Percorra todos os handlers de rota do backend, sem utilizar amostragem.

Inclua também:

- Server Actions;
- GraphQL resolvers;
- Endpoints RPC;
- Funções serverless;
- Jobs e workers que aceitem referências a objetos;
- Procedures e funções privilegiadas;
- Operações internas acessíveis por outros componentes.

Para cada operação baseada em ID, verifique:

1. Se o objeto realmente existe;
2. Se pertence ao usuário autenticado ou ao tenant correto;
3. Se o usuário possui autorização para a operação específica;
4. Se a verificação ocorre no servidor;
5. Se a operação pode ser realizada por outro caminho sem a mesma validação;
6. Se a verificação é feita no próprio contexto da consulta ou operação de escrita, evitando condições de corrida e verificações desacopladas.

Investigue IDs de:

- Usuários;
- Empresas;
- Funcionários;
- Documentos;
- Arquivos;
- Registros financeiros;
- Contratos;
- Relatórios;
- Pedidos;
- Recursos compartilhados;
- Qualquer outra entidade protegida.

Não considere UUIDs ou identificadores difíceis de adivinhar como mecanismos de autorização.

Para cada handler, registre a existência ou ausência de uma verificação efetiva de posse e autorização.

## 2.4. CHAVES EXPOSTAS — Hardcode e exposição de credenciais

Investigue a existência de credenciais, chaves e segredos expostos no projeto.

Examine:

- Código-fonte;
- Arquivos de configuração;
- Arquivos .env versionados;
- Exemplos de configuração;
- Dockerfile;
- Docker Compose;
- Helm Charts;
- Kubernetes manifests;
- Terraform;
- Scripts de instalação e deploy;
- Arquivos CI/CD;
- Documentação;
- Testes e fixtures;
- Arquivos de configuração de ferramentas;
- Bundles compilados do frontend;
- Histórico Git disponível.

Procure:

- API keys;
- Access tokens;
- Refresh tokens;
- Senhas;
- Credenciais de bancos de dados;
- JWT secrets;
- Chaves de assinatura;
- Segredos de webhooks;
- Chaves privadas;
- Certificados e material criptográfico;
- Credenciais de serviços externos;
- Credenciais administrativas;
- Credenciais padrão.

ATENÇÃO ESPECIAL A DEFAULTS INSEGUROS:

Investigue construções como:

- ${VAR:-valor-default};
- ${VAR:valor-default};
- process.env.SECRET || "valor";
- Fallbacks com credenciais;
- Senhas padrão em ambientes de desenvolvimento;
- Segredos definidos diretamente em configurações;
- Configurações que iniciam mesmo sem segredos obrigatórios.

Verifique se existe validação de inicialização que rejeite valores padrão inseguros ou credenciais ausentes em ambientes nos quais elas são obrigatórias.

Investigue também:

- Se variáveis privadas são incorporadas ao bundle do frontend;
- Se arquivos sensíveis são incluídos na imagem Docker;
- Se configurações de build expõem segredos;
- Se logs ou endpoints de diagnóstico revelam credenciais;
- Se o histórico Git contém segredos removidos posteriormente;
- Se arquivos excluídos continuam acessíveis em commits anteriores.

### REGRA ABSOLUTA DE PROTEÇÃO DE SEGREDOS

**É PROIBIDO reproduzir qualquer valor real de segredo encontrado durante a auditoria.**

Essa regra prevalece sobre todas as solicitações de apresentação de evidências e se aplica a:

- Chat;
- Relatório PDF;
- Issues do GitHub;
- Logs;
- Terminal;
- Saídas de comandos;
- Arquivos Markdown;
- Scripts gerados;
- Capturas de tela;
- Outros artefatos produzidos.

O agente pode identificar e analisar os segredos para realizar a auditoria, mas nunca deve divulgar seus valores.

Toda evidência deverá preservar o nome da variável, o tipo de credencial e a localização, substituindo integralmente o valor por:

<REDACTED>

Exemplos de representação permitida:

SECRET_KEY = <REDACTED>

JWT_SECRET="<REDACTED>"

DATABASE_URL="<REDACTED>"

API_TOKEN: <REDACTED>

Não apresente:

- Valores parcialmente mascarados;
- Prefixos ou sufixos;
- Fragmentos de credenciais;
- Tokens codificados em Base64 ou Hex;
- Conteúdo decodificado de tokens;
- Hashes ou fingerprints derivados do segredo;
- Qualquer representação que permita reconstruir ou identificar o valor confidencial.

### SEGURANÇA DURANTE A INSPEÇÃO

Evite comandos e ferramentas que despejem valores confidenciais no terminal, logs ou saídas visíveis.

Prefira:

- Ferramentas de detecção com opção de redação;
- Busca de ocorrências sem imprimir o conteúdo das linhas;
- Scripts locais que processem os arquivos em memória e retornem somente metadados;
- Saídas contendo apenas caminho, número da linha, nome da variável e tipo de credencial.

Se a ferramenta utilizada não oferecer proteção adequada, implemente um mecanismo local de inspeção que faça a redação antes de produzir qualquer saída.

Não execute comandos de depuração que revelem credenciais.

Não registre segredos em arquivos temporários, scripts, histórico de comandos ou documentação.

Não envie segredos encontrados para APIs externas, serviços de validação, scanners online ou ferramentas de terceiros.

Não tente autenticar ou testar credenciais encontradas contra serviços reais.

Se não for possível realizar determinada inspeção sem expor uma credencial, registre a limitação e não execute a operação insegura.

### HISTÓRICO GIT

Examine o histórico Git disponível para identificar credenciais commitadas anteriormente.

Para cada ocorrência, registre:

- Arquivo afetado;
- Linha correspondente, quando recuperável;
- Commit;
- Referência Git;
- Tipo de credencial;
- Se está presente na versão atual ou somente no histórico;
- Se a versão atual ainda contém a exposição.

Não reproduza o valor do segredo nem mesmo quando ele tiver sido removido do código atual.

Não presuma que a remoção do arquivo ou a alteração do valor eliminou a exposição histórica.

### DIFERENCIAÇÃO ENTRE CHAVES PÚBLICAS E SEGREDOS

Não classifique automaticamente toda chave encontrada no frontend como vulnerabilidade.

Verifique a finalidade e o modelo de segurança de cada credencial.

Considere que algumas chaves são projetadas para exposição pública, como:

- Chaves públicas do Supabase;
- Configurações públicas do Firebase;
- Variáveis NEXT_PUBLIC_*;
- Variáveis VITE_*;
- Identificadores públicos de serviços.

A presença de uma chave pública não representa, isoladamente, uma vulnerabilidade.

Investigue os controles de segurança que protegem os recursos associados.

Considere, por exemplo, que uma chave pública do Supabase não substitui políticas RLS adequadas.

Não confunda identificadores públicos com credenciais administrativas.

### CLASSIFICAÇÃO DE EXPOSIÇÕES

Diferencie:

- Segredo real identificado no código;
- Segredo potencialmente real;
- Credencial padrão insegura;
- Valor fictício utilizado em testes;
- Exemplo documental;
- Identificador público;
- Exposição histórica;
- Exposição no bundle frontend.

Não afirme que uma credencial está ativa ou válida sem evidência verificável.

Caso não seja possível determinar sua validade, descreva-a como potencial credencial comprometida e recomende avaliação e rotação.

**Exemplo de evidência correta:**

Arquivo: config/secrets.ts  
Linha: 18  
Trecho: JWT_SECRET = <REDACTED>  
Descrição: segredo de assinatura JWT definido diretamente no código-fonte.

## 2.5. INPUTS SEM TRATAMENTO — XSS e injeção de conteúdo HTML

Investigue fluxos de dados controlados pelo usuário que possam atingir contextos de execução de HTML ou JavaScript.

### FRONTEND

Procure:

- innerHTML;
- outerHTML;
- dangerouslySetInnerHTML;
- v-html;
- [innerHTML];
- Equivalentes do framework utilizado;
- Renderização de Markdown;
- Renderização de HTML fornecido pelo usuário;
- Templates dinâmicos;
- URLs controladas por usuários em href e src;
- Protocolos javascript:;
- eval();
- new Function();
- Execução dinâmica de scripts;
- Bibliotecas de renderização que aceitem conteúdo HTML.

Investigue se dados controláveis pelo usuário chegam aos pontos de renderização.

Para cada ponto encontrado, verifique:

1. A origem do dado;
2. O caminho percorrido até a renderização;
3. Se existe sanitização adequada;
4. Se a sanitização ocorre antes do uso;
5. Se é utilizada uma biblioteca apropriada;
6. Se as configurações da biblioteca permitem conteúdo perigoso;
7. Se há possibilidade de contornar a sanitização;
8. Se o contexto de saída exige codificação específica.

Verifique se bibliotecas como DOMPurify ou equivalentes estão presentes e se são realmente aplicadas nos pontos relevantes.

A existência de uma dependência de sanitização não comprova proteção.

Avalie separadamente HTML, atributos, URLs, JavaScript e outros contextos de saída.

### BACKEND

Investigue dados fornecidos pelo usuário utilizados em:

- Templates HTML;
- E-mails;
- Notificações;
- Relatórios;
- Documentos;
- Respostas HTML;
- Mensagens renderizadas em navegadores;
- Templates de terceiros.

Verifique se ocorre escape ou sanitização compatível com o contexto de saída.

Diferencie dados inseridos em HTML, atributos, URLs, JavaScript e conteúdo textual.

Não classifique automaticamente toda utilização de HTML como vulnerabilidade. Demonstre o fluxo de dados e a possibilidade real de execução de conteúdo não confiável.

# 3. METODOLOGIA E REGRAS GERAIS DA AUDITORIA

## 3.1. Somente achados verificáveis

Reporte apenas vulnerabilidades sustentadas por evidências do código real.

É proibido:

- Inventar vulnerabilidades;
- Inferir implementações não existentes;
- Presumir que determinada proteção está ausente sem examinar sua implementação;
- Classificar padrões de código como vulneráveis sem demonstrar o contexto;
- Criar números de linha aproximados;
- Afirmar que algo foi testado quando apenas foi inspecionado;
- Tratar recomendações preventivas como vulnerabilidades comprovadas;
- Criar Issues para riscos hipotéticos sem evidência.

Se uma hipótese não puder ser confirmada, registre-a separadamente como limitação ou ponto inconclusivo, sem contabilizá-la como vulnerabilidade confirmada.

## 3.2. Evidências obrigatórias

Para cada achado, apresente:

1. Identificador único;
2. Categoria;
3. Título;
4. Severidade;
5. Caminho do arquivo;
6. Número exato da linha;
7. Trecho relevante do código;
8. Descrição técnica;
9. Origem e condição de explorabilidade;
10. Por que a falha é explorável;
11. Impacto potencial;
12. Condições necessárias para exploração;
13. Sugestão de correção.

Use referências de código suficientemente pequenas para demonstrar o problema.

As evidências devem ser reproduzíveis por outro desenvolvedor que consulte o mesmo repositório.

Não apresente arquivos inteiros sem necessidade.

**A política de redação de segredos da seção 2.4 é obrigatória também para todos os trechos de código apresentados como evidência.**

Se um achado envolver vários arquivos, cite cada arquivo e suas respectivas linhas.

## 3.3. Severidade

Utilize as classificações:

- Crítica;
- Alta;
- Média;
- Baixa;
- Informativa.

Considere, na classificação:

- Impacto sobre confidencialidade;
- Impacto sobre integridade;
- Impacto sobre disponibilidade;
- Privilégios necessários;
- Complexidade de exploração;
- Alcance dos recursos afetados;
- Quantidade e sensibilidade dos dados;
- Possibilidade de exploração remota;
- Existência de controles compensatórios;
- Condições necessárias para exploração.

Critérios orientativos:

**Crítica:** comprometimento amplo do sistema, acesso administrativo irrestrito, exposição massiva de dados altamente sensíveis ou execução de operações privilegiadas com consequências graves e sem controles efetivos.

**Alta:** acesso não autorizado significativo, bypass de autorização, comprometimento de contas, exposição relevante de informações ou alteração indevida de dados importantes.

**Média:** impacto limitado, exploração condicionada ou acesso indevido a recursos de alcance restrito.

**Baixa:** falha com impacto reduzido, exploração difícil ou consequências limitadas.

**Informativa:** observação técnica, melhoria preventiva ou configuração sem vulnerabilidade demonstrada.

Justifique individualmente a severidade de cada achado.

Não atribua criticidade elevada apenas porque a vulnerabilidade pertence a uma categoria importante.

Quando aplicável, considere CVSS como referência complementar, sem inventar pontuação.

## 3.4. Condições de explorabilidade

Informe se a vulnerabilidade depende de:

- Feature flag;
- Configuração específica;
- Ambiente de produção;
- Determinado papel de usuário;
- Permissões especiais;
- Funcionalidade habilitada;
- Interação da vítima;
- Estado específico da aplicação;
- Configuração insegura de infraestrutura;
- Dependência de outro componente vulnerável.

Diferencie claramente vulnerabilidade presente no código de vulnerabilidade efetivamente explorável nas condições verificadas.

## 3.5. Registro dos pontos fortes

Registre também tudo que foi verificado e está CORRETO.

Exemplos:

- Router X valida autenticação e autorização em todos os handlers examinados;
- Tabelas X, Y e Z possuem policies RLS compatíveis com seu isolamento;
- Operações de escrita verificam propriedade do recurso;
- Server Actions exigem autorização no servidor;
- Configurações de produção rejeitam segredos ausentes;
- Conteúdo HTML não confiável é sanitizado antes da renderização.

Para cada ponto forte, informe:

- Arquivo ou componente;
- Linhas ou referências relevantes;
- Controle encontrado;
- O que ele protege;
- Quais partes foram efetivamente examinadas.

Não generalize um controle encontrado em uma rota para todo o sistema.

## 3.6. Registro da cobertura

Produza um inventário objetivo do que foi examinado.

Inclua, quando aplicável:

- Total de handlers de backend identificados;
- Total de handlers efetivamente revisados;
- Server Actions identificadas e revisadas;
- GraphQL resolvers identificados e revisados;
- Endpoints RPC identificados e revisados;
- WebSockets examinados;
- Jobs e workers examinados;
- Procedures e funções privilegiadas examinadas;
- Tabelas e respectivos mecanismos de isolamento;
- Policies RLS examinadas;
- Arquivos de configuração examinados;
- Arquivos de infraestrutura examinados;
- Arquivos do frontend examinados;
- Pontos de renderização e sanitização examinados;
- Arquivos e referências Git disponíveis para inspeção.

Diferencie claramente:

- Verificado e protegido;
- Verificado e vulnerável;
- Não aplicável;
- Não verificado;
- Verificação inconclusiva.

Não declare cobertura integral quando existirem arquivos inacessíveis, código gerado não examinado, dependências indisponíveis, histórico Git incompleto ou outras limitações relevantes.

A quantidade de pontos fortes não substitui o registro de cobertura.

## 3.7. Controle de escopo e integridade do projeto

A auditoria deve ser executada em modo somente leitura em relação ao código-fonte, configurações funcionais, banco de dados e infraestrutura auditada.

Não:

- Corrija vulnerabilidades automaticamente;
- Altere regras de negócio;
- Modifique permissões;
- Aplique migrations;
- Modifique dados;
- Faça deploy;
- Rotacione credenciais;
- Altere configurações de produção;
- Execute testes destrutivos;
- Realize tentativas de exploração contra sistemas externos;
- Acesse produção sem autorização expressa.

As únicas alterações permitidas nesta tarefa são os arquivos de documentação, relatório, gráficos e script gerador solicitados.

Não envie dados sensíveis do projeto para ferramentas ou serviços externos.

Não instale dependências globalmente.

# 4. FORMATO DO RESULTADO DA AUDITORIA NO CHAT

Apresente o resultado organizado nas seguintes seções:

1. Stack e arquitetura identificadas;
2. Resumo executivo;
3. Inventário e cobertura da auditoria;
4. Achados por categoria;
5. Pontos fortes verificados;
6. Limitações e verificações inconclusivas;
7. Recomendações priorizadas;
8. Arquivos gerados.

Para cada categoria:

- Apresente os achados encontrados;
- Relacione arquivo por arquivo;
- Informe as linhas exatas;
- Inclua trechos de código;
- Justifique explorabilidade e severidade;
- Registre também os controles corretos examinados.

Quando uma categoria não se aplicar à arquitetura, declare expressamente:

**Não aplicável à stack identificada.**

Quando não forem encontradas vulnerabilidades, declare:

**Nenhuma vulnerabilidade confirmada nesta categoria dentro do escopo efetivamente examinado.**

Não confunda ausência de achados com prova de inexistência absoluta de vulnerabilidades.

# 5. GERAÇÃO DO RELATÓRIO EM PDF

Após concluir a auditoria, gere um relatório técnico em português brasileiro.

Arquivo obrigatório:

docs/security-audit/relatorio-auditoria-seguranca.pdf

O relatório deve ter apresentação profissional, organização visual consistente, linguagem técnica clara e legibilidade adequada.

Utilize bibliotecas e ferramentas já disponíveis sempre que possível.

A estrutura obrigatória é:

## A. CAPA

Título:

**Relatório de Auditoria de Segurança — <nome do projeto>**

Inclua:

- Nome do projeto;
- Data da auditoria;
- Escopo auditado;
- Stack identificada;
- Nota metodológica explicando como cada categoria foi mapeada para os mecanismos reais da arquitetura.

## B. RESUMO EXECUTIVO

Apresente:

- Total de achados;
- Distribuição por severidade;
- Distribuição por categoria;
- Quantidade de pontos fortes;
- Cobertura da auditoria;
- Principais riscos encontrados.

Gere:

1. Gráfico de rosca por severidade;
2. Gráfico de barras por categoria.

Paleta obrigatória:

- Crítica: #B91C1C;
- Alta: #EA580C;
- Média: #D97706;
- Baixa: #2563EB;
- Informativa: #6B7280;
- Pontos fortes: #059669.

Não inclua pontos fortes na contagem de vulnerabilidades.

Quando uma categoria não tiver achados, represente seu valor como zero.

Se não houver achados, apresente os gráficos sem inventar valores e informe que nenhuma vulnerabilidade foi confirmada no escopo examinado.

## C. PONTOS FORTES

Apresente os controles efetivamente verificados e que estão corretos.

Para cada item, informe:

- Componente protegido;
- Evidência;
- Caminho e linhas;
- Descrição da proteção;
- Abrangência da verificação.

## D. PONTOS FRACOS

Apresente os principais riscos identificados e seus impactos.

Diferencie vulnerabilidades confirmadas de limitações e observações preventivas.

## E. ACHADOS DETALHADOS

Organize os achados por categoria.

Utilize tabela com as colunas:

| Severidade | Arquivo:linha | Descrição |

Cada achado deve possuir um identificador único e um chip de severidade visualmente destacado.

Após a tabela resumida, apresente a análise detalhada de cada achado:

- Identificador;
- Título;
- Severidade;
- Arquivo e linhas;
- Trecho de código;
- Descrição;
- Condição de explorabilidade;
- Impacto;
- Correção recomendada.

Redija e exiba todas as evidências de maneira segura, respeitando integralmente a redação de segredos.

## F. RECOMENDAÇÕES PRIORIZADAS

Organize as correções por prioridade:

- P1 — Correção urgente;
- P2 — Correção de alta prioridade;
- P3 — Correção de prioridade normal;
- P4 — Melhorias preventivas.

Explique a ordem das prioridades considerando risco, impacto e facilidade de exploração.

Associe cada recomendação aos identificadores dos achados correspondentes.

Não crie recomendações que dependam de vulnerabilidades não confirmadas sem identificá-las como preventivas.

## G. LIMITAÇÕES DA AUDITORIA

Registre:

- Arquivos não examinados;
- Componentes inacessíveis;
- Dependências indisponíveis;
- Histórico Git incompleto;
- Limitações de inspeção;
- Funcionalidades não verificadas;
- Qualquer outra restrição relevante.

Não omita limitações para tornar o relatório aparentemente mais completo.

## H. ISSUES PARA O GITHUB

**Esta deve ser a última seção do PDF.**

Para cada achado acionável, gere o conteúdo completo de uma Issue em Markdown, pronta para copiar e colar no GitHub.

Delimite cada Issue utilizando:

--- ISSUE 1 ---

[conteúdo completo]

--- FIM ISSUE 1 ---

Cada Issue deverá conter:

**Título:**

[Segurança] <descrição curta da falha>

**Labels sugeridas:**

- security;
- severidade: critical, high, medium ou low, conforme a classificação.

**Descrição do problema:**

Explique a vulnerabilidade identificada e por que ela é explorável.

**Evidência:**

- Arquivo e linha;
- Trecho relevante do código;
- Contexto técnico.

**Impacto:**

Explique as consequências possíveis.

**Sugestão de correção:**

Apresente uma abordagem técnica adequada à stack identificada.

**Critérios de aceite:**

Inclua checklist objetivo e verificável para confirmar que a correção foi implementada.

Exemplo:

- [ ] A operação exige autenticação válida.
- [ ] O backend verifica a autorização independentemente do frontend.
- [ ] O acesso a recursos de outros tenants é bloqueado.
- [ ] Testes automatizados comprovam o isolamento.
- [ ] Os fluxos legítimos continuam funcionando.

Agrupe achados relacionados em uma Issue quando isso fizer sentido tecnicamente.

Por exemplo, vários defaults inseguros de credenciais podem ser agrupados quando compartilham a mesma causa e solução.

Evite criar Issues redundantes ou excessivamente fragmentadas.

Não crie Issues para observações meramente informativas sem necessidade de ação.

**REGRA DE SEGURANÇA:** nenhuma Issue pode conter valores reais de credenciais, tokens, senhas, chaves privadas ou outros segredos. Utilize exclusivamente <REDACTED> nas evidências correspondentes.

# 6. REGRAS TÉCNICAS DE GERAÇÃO DO PDF

Não instale ferramentas ou bibliotecas globalmente.

Utilize, preferencialmente:

- Python em ambiente virtual isolado;
- ReportLab para geração do PDF;
- Matplotlib para gráficos;
- Outra ferramenta equivalente, caso já esteja disponível na stack local.

Se utilizar Python:

1. Crie um ambiente virtual isolado;
2. Instale apenas as dependências necessárias dentro desse ambiente;
3. Não adicione o ambiente virtual ao Git;
4. Não altere dependências funcionais do projeto.

Crie o script gerador em:

docs/security-audit/generate-report.py

O script deve permitir regenerar o relatório posteriormente sem necessidade de repetir a auditoria.

Quando possível, mantenha os dados da auditoria estruturados separadamente da lógica de apresentação, evitando que alterações visuais exijam reconstruir manualmente o conteúdo.

O script e seus dados auxiliares não devem conter segredos reais.

### PADRÃO VISUAL

- Papel A4;
- Margens aproximadas de 2 cm;
- Cabeçalho e rodapé;
- Nome do relatório;
- Numeração das páginas;
- Tipografia legível;
- Hierarquia visual consistente;
- Tabelas com cabeçalhos destacados;
- Chips de severidade;
- Gráficos com legendas;
- Quebras de página adequadas;
- Trechos de código com fonte monoespaçada;
- Cores consistentes com a paleta especificada.

Evite:

- Texto cortado;
- Tabelas ultrapassando as margens;
- Gráficos distorcidos;
- Legendas sobrepostas;
- Caracteres incompatíveis com a fonte;
- Páginas com conteúdo excessivamente comprimido;
- Blocos de código ilegíveis;
- Issues divididas de maneira que comprometa sua cópia e compreensão.

As Issues devem preservar a formatação Markdown dentro dos blocos delimitadores.

### VERIFICAÇÃO DO PDF

Depois de gerar o relatório:

1. Confirme que o arquivo foi criado no caminho solicitado;
2. Verifique o número de páginas;
3. Confirme a integridade do PDF;
4. Rasterize as páginas, se possível;
5. Inspecione visualmente as páginas;
6. Verifique a renderização dos gráficos;
7. Verifique tabelas, margens e quebras;
8. Confira a legibilidade dos trechos de código;
9. Verifique se as Issues estão completas;
10. Corrija os defeitos encontrados e gere novamente o documento.

Não considere o relatório concluído apenas porque o arquivo PDF foi criado com sucesso.

# 7. CRITÉRIOS DE CONCLUSÃO

A tarefa somente poderá ser considerada concluída quando:

- A stack tiver sido identificada;
- As cinco categorias tiverem sido examinadas ou justificadas como não aplicáveis;
- Todos os pontos de entrada identificados tiverem sido inventariados;
- Os handlers e demais mecanismos de acesso tiverem sido revisados sistematicamente;
- Os achados possuírem evidências verificáveis;
- Os segredos estiverem integralmente protegidos contra divulgação;
- Os pontos fortes estiverem documentados;
- A cobertura e as limitações estiverem registradas;
- As recomendações estiverem priorizadas;
- As Issues acionáveis estiverem prontas;
- O script gerador estiver presente;
- O PDF tiver sido criado e inspecionado visualmente.

Não esconda falhas de execução nem declare etapas concluídas sem evidências.

# 8. ENTREGA FINAL

Ao terminar, entregue:

1. O relatório PDF:

   docs/security-audit/relatorio-auditoria-seguranca.pdf

2. O script gerador:

   docs/security-audit/generate-report.py

3. Eventuais arquivos auxiliares de dados ou recursos utilizados na geração do relatório.

4. A lista completa dos achados no chat, organizada por categoria, arquivo e linha.

5. Os pontos fortes verificados.

6. O resumo de cobertura, limitações e componentes não examinados.

7. O caminho de todos os arquivos gerados.

**IMPORTANTE:** não considere a auditoria concluída se apenas gerar o PDF. A inspeção do código, a verificação dos achados e a validação visual do documento fazem parte da tarefa.
