# ARTEFATO DO PROJETO AVALIATIVO INTEGRADOR — SUPORTE DE TI (SENAI/SC)
## REGISTRO COMPLETO DA ABA ATENDIMENTO (MARKDOWN)

**Integrantes / Autor:** Luiz Ricardo Dias<br>
**Serviço Afetado:** API REST Backend — Módulo de Empréstimos e Renovação (`biblioteca-api`)  
**Número do Chamado:** INC-2026-0884  
**Data do Atendimento:** 28/11/2026  
**Status Final:** Encerrado com Sucesso / Resolvido (v1.2.1 publicada)

---

## 1. CASO ESCOLHIDO / JUSTIFICATIVA DA ESCOLHA / CONTEXTO DO SERVIÇO

### 1.1 Contexto do Serviço
O sistema **SCTEC Biblioteca** é uma plataforma corporativa composta por um front-end web (utilizado pelos bibliotecários nos balcões de atendimento) e por aplicações mobile/web utilizadas pelos alunos para consulta de acervo, reserva e renovação de exemplares. 

O coração do sistema é o microserviço **`biblioteca-api`**, uma API REST backend desenvolvida em Node.js/Express (gerenciada via container Docker no cluster de aplicações) conectada a um banco de dados relacional **PostgreSQL 15**. O endpoint crítico do serviço é o `POST /api/v1/emprestimos/renovar`, responsável por processar a validação de débitos, checar a disponibilidade do acervo, estender o prazo de devolução e emitir o comprovante digital.

### 1.2 Justificativa da Escolha
A escolha desse cenário baseia-se na relevância prática de arquiteturas modernas baseadas em APIs REST no mercado de TI. A falha simulada (vazamento de conexões com banco de dados — *Connection Leak*) é um dos problemas mais clássicos em ambientes de produção sob alta concorrência. Esse cenário permite exercitar perfeitamente o ciclo completo de suporte ITIL 4:
* **Nível 1 (N1):** Acolhimento do usuário, escuta ativa, triagem, testes de conectividade de borda via `curl` e registro sanitizado do sintoma (HTTP 504).
* **Nível 2 (N2):** Análise de métricas de infraestrutura, identificação do esgotamento do pool de conexões do banco de dados e aplicação de **solução de contorno (workaround)** autorizada para restaurar a operação imediatamente.
* **N3 (Engenharia de Software):** Inspeção de código-fonte, identificação da causa raiz em tratamento de exceções, desenvolvimento da **correção definitiva** via Pull Request e deploy em janela controlada.

### 1.3 Registro de Leitura do Pacote e Mapeamento (Fatos vs. Lacunas)
| Item Mapeado | O que a documentação/contexto informa | Efeito prático no suporte | Pendência / Dúvida registrada (Lacuna) |
| :--- | :--- | :--- | :--- |
| **Serviço Crítico** | API REST Backend (`biblioteca-api`) no endpoint `/renovar`. | Impacto direto no balcão e no portal do aluno. | A API possui integração direta com gateway de pagamento de multas externo? *(Registrado como pendente - N2 confirmou que não)*. |
| **Alçada N1** | Diagnóstico inicial, testes HTTP externos, validação de login. Sem acesso SSH a servidores ou DB. | N1 restringe ação à coleta de evidências externas e orientações temporárias. | N1 possui acesso a métricas do Nginx Gateway? *(Sim, através do painel de monitoramento de borda)*. |
| **Alçada N2** | Acesso ao Docker/Kubernetes, logs de infraestrutura e execução de POP de contorno. | N2 pode reiniciar containers e ajustar variáveis de ambiente do pool. | Há janela para reinício imediato do container? *(Sim, contorno aprovado para mitigar P1)*. |
| **Alçada N3** | Acesso ao repositório Git, depuração de código-fonte e alteração na base de dados. | N3 é responsável pelo patch de código e deploy da v1.2.1. | Qual a periodicidade da janela regular de deploy? *(Janela diária às 22h ou emergencial sob aprovação de mudança)*. |

---

## 2. TICKET E SOLICITANTE FICTÍCIO

* **Número do Chamado:** INC-2026-0884
* **Data/Hora de Abertura:** 28/11/2026 às 09:15:22 (Horário de Brasília)
* **Canal de Abertura:** Chat do Service Desk de TI
* **Solicitante:** Marcos Andrade (Bibliotecário Chefe — Ramal 4102)
* **Unidade / Setor:** Biblioteca Central — Campus Florianópolis
* **Serviço Afetado:** API REST Backend — Módulo de Empréstimos e Renovação (`biblioteca-api`)
* **Relato do Solicitante:** *"Os alunos estão na fila do balcão e não conseguimos renovar nenhum livro. A tela fica carregando por quase um minuto e depois aparece 'Erro 504 — Gateway Timeout'. O problema começou por volta das 09:00 e todos os atentes do balcão estão parados."*

---

## 3. SINTOMA E COMPORTAMENTO ESPERADO

* **Sintoma Relatado (Comportamento Anômalo):** Ao submeter uma requisição de renovação de exemplar pelo painel ou via aplicativo, a requisição trava por 60 segundos e é interrompida com status HTTP 504 (Gateway Timeout). O mesmo ocorre em chamadas diretas ao endpoint `POST /api/v1/emprestimos/renovar`.
* **Comportamento Esperado (Serviço Normalizado):** O endpoint deve processar a renovação em menos de 500ms, atualizando a data de devolução no banco de dados e retornando o payload JSON com HTTP 200 (OK) e o comprovante da renovação.

---

## 4. CLASSIFICAÇÃO / IMPACTO / URGÊNCIA / PRIORIDADE

### 4.1 Matriz de Classificação ITIL
* **Tipo de Demanda:** Incidente (Interrupção não planejada de serviço de TI).
* **Categoria:** Aplicação / API REST / Banco de Dados.
* **Impacto:** **Alto** — Impede o funcionamento de todas as estações de atendimento nos balcões da Biblioteca Central e bloqueia o autosserviço de renovação via app para mais de 3.000 estudantes do campus.
* **Urgência:** **Alta** — Formação de filas nos balcões, risco de geração indevida de multas de atraso aos alunos e paralisação de processos operacionais do setor.
* **Prioridade Final:** **P1 — CRÍTICO**

### 4.2 Acordo de Nível de Serviço (SLA Acordado)
* **Tempo de Primeira Resposta (N1):** Até 15 minutos *(Realizado em 7 minutos)*.
* **Tempo para Solução de Contorno (N2):** Até 2 horas *(Realizado em 35 minutos)*.
* **Tempo para Solução Definitiva (N3):** Até 24 horas com janela programada *(Realizado em 6 horas)*.

---

## 5. LIMITES DE AUTORIZAÇÃO (ALÇADA N1, N2, N3)

Para garantir a governança e a segurança da informação (R3 e R8), foram respeitados rigorosamente os seguintes limites operacionais:

* **Alçada Nível 1 (Service Desk):**
  * *Permitido:* Acolher o usuário, validar a identidade do solicitante, realizar testes de conectividade externa (`curl`/Postman), analisar logs de borda do Gateway HTTP, classificar o ticket e registrar handoff.
  * *Proibido:* Acessar o servidor via SSH, alterar configurações de infraestrutura, reiniciar serviços ou modificar banco de dados.
* **Alçada Nível 2 (Suporte a Aplicações e Infraestrutura):**
  * *Permitido:* Inspecionar métricas do container, analisar logs internos de aplicação e banco de dados, aplicar POP de contorno autorizado (reinício de container Docker e ajuste temporário de variáveis do pool de conexões).
  * *Proibido:* Alterar o código-fonte da aplicação no repositório Git ou realizar alterações diretas de schema/código em produção sem janela de mudança.
* **Alçada Nível 3 (Engenharia de Software / Banco de Dados):**
  * *Permitido:* Inspecionar o código-fonte no Git, reproduzir o problema em ambiente de homologação, refatorar código, aprovar Pull Requests, realizar testes de carga e efetuar deploy da nova versão (`v1.2.1`) em janela aprovada.

---

## 6. LINHA DO TEMPO DETALHADA DO ATENDIMENTO

| Horário | Nível | Atendente / Equipe | Ação Realizada / Decisão Técnica | Status do Chamado |
| :--- | :--- | :--- | :--- | :--- |
| **09:15** | N1 | Agente N1 (Service Desk) | Recebimento do relato do usuário via chat, validação da identidade e abertura do chamado INC-2026-0884. | Novo |
| **09:18** | N1 | Agente N1 (Service Desk) | Execução de testes de conectividade externa via `curl`. Confirmação do erro HTTP 504 no endpoint `/renovar`. Outros endpoints estáticos da API (ex.: `/busca`) estão operando. | Em triagem |
| **09:22** | N1 | Agente N1 (Service Desk) | Classificação como P1-Crítico. Orientação temporária ao bibliotecário para anotar renovações urgentes em formulário de contingência sem reenviar requisições repetidas. | Em triagem |
| **09:25** | N1 | Agente N1 (Service Desk) | Redação da nota de Handoff formal e transferência do ticket para a fila do N2 — Aplicações. | Escalonado (N1→N2) |
| **09:30** | N2 | Analista N2 (Infra/App) | Preservação de evidências técnicas. Análise dos logs do container Docker e métricas do PostgreSQL. Identificação da exaustão do pool de conexões (`HikariPool-1 - Connection is not available`). | Em atendimento |
| **09:42** | N2 | Analista N2 (Infra/App) | Aplicação do POP de Contorno (POP-APP-04): reinício gracioso do container `biblioteca-api` e expansão temporária do pool de conexões de 20 para 50. | Em atendimento |
| **09:50** | N2 | Analista N2 (Infra/App) | Validação do contorno com o solicitante. Serviço restabelecido no balcão. Envio de mensagem de atualização ao usuário. | Em atendimento (Contornado) |
| **10:05** | N2 | Analista N2 (Infra/App) | Registro do padrão recorrente de consumo de conexões e escalonamento do ticket para o N3 (Engenharia) para investigação da causa raiz. | Escalonado (N2→N3) |
| **11:15** | N3 | Eng. de Software (N3) | Análise do código-fonte Node.js/Express. Localização da falha no arquivo `src/controllers/EmprestimoController.js`: ausência de liberação da conexão no bloco `catch` em exceções de validação de datas. | Em atendimento |
| **14:00** | N3 | Eng. de Software (N3) | Reprodução da falha em ambiente de homologação. Desenvolvimento do patch de correção incluindo bloco `finally { connection.release(); }`. | Em atendimento |
| **14:45** | N3 | Eng. de Software (N3) | Execução de testes de carga simulando 200 requisições concorrentes. Confirmação de estabilidade do pool de conexões (0 conexões presas). | Em atendimento |
| **15:15** | N3 | Eng. de Software (N3) | Submissão do Pull Request #402, code review aprovado e agendamento do deploy da versão `v1.2.1` para a janela de manutenção das 15:30. | Aguardando Janela |
| **15:35** | N3 | Eng. de Software (N3) | Execução do deploy da versão `v1.2.1` via pipeline CI/CD em produção sem indisponibilidade. | Em atendimento |
| **16:00** | N3 | Eng. de Software (N3) | Validação pós-deploy concluída com sucesso. Monitoramento por 25 minutos com 0 erros HTTP 504. | Resolvido |
| **16:15** | N1 | Agente N1 (Service Desk) | Contato final com o solicitante para validação da solução, envio da mensagem de encerramento e publicação do Artigo de Conhecimento (KB-3049). | Encerrado |

---

## 7. INVESTIGAÇÃO N1 / EVIDÊNCIAS E HIPÓTESES

### 7.1 Atuação do N1
O atendente N1 aplicou o protocolo de escuta ativa e triagem estruturada:
1. Confirmou que a falha afetava todas as estações do balcão e também chamadas via app (descartando problema no computador local do solicitante).
2. Verificou que o endpoint de consulta (`GET /api/v1/livros/busca`) respondia normalmente com HTTP 200, isolando o problema exclusivamente no fluxo de escrita/atualização de empréstimos (`POST /api/v1/emprestimos/renovar`).

### 7.2 Hipótese Formulada no N1
* **Hipótese N1:** O backend da API está enfrentando indisponibilidade ou bloqueio no processamento de transações de banco de dados no microserviço de renovação, causando o estouro do tempo limite do Nginx Reverse Proxy (60s). *Grau de Confiança: Alto.*

### 7.3 Evidência 1 — Teste de Conectividade Externa HTTP (N1)
```http
POST /api/v1/emprestimos/renovar HTTP/1.1
Host: api-biblioteca.senai.br
Authorization: Bearer [REDACTED_JWT_TOKEN]
Content-Type: application/json

{
  "aluno_id": "ALU-99482",
  "exemplar_id": "LIV-88219"
}

HTTP/1.1 504 Gateway Timeout
Date: Sat, 28 Nov 2026 09:18:04 GMT
Server: nginx/1.24.0
Content-Type: text/html
Connection: keep-alive
Content-Length: 167

<html>
<head><title>504 Gateway Timeout</title></head>
<body>
<center><h1>504 Gateway Timeout</h1></center>
<hr><center>nginx/1.24.0</center>
</body>
</html>
```
*Descrição da Evidência 1:* Requisição `curl` executada pelo N1 evidenciando que a API não respondeu dentro da janela de 60 segundos, retornando o código HTTP 504 sanitizado (token JWT ocultado).

---

## 8. DECISÃO DE RESOLUÇÃO OU ESCALONAMENTO

* **Decisão do N1:** Devido às restrições de alçada (N1 não possui privilégios de acesso a containers ou servidores de banco de dados) e pela gravidade do impacto (P1 — Crítico), o N1 determinou o **escalonamento imediato ao Nível 2 (Aplicações/Infra)**, acompanhado do registro sanitizado da Evidência 1 e da orientação preventiva ao usuário.

---

## 9. HANDOFF E SOLUÇÃO DE CONTORNO (N2)

### 9.1 Nota de Handoff N1 → N2
```text
================================================================================
TRANSFERÊNCIA DE CHAMADO (HANDOFF N1 -> N2)
--------------------------------------------------------------------------------
Chamado: INC-2026-0884 | Prioridade: P1 - CRÍTICO
Solicitante: Marcos Andrade (Biblioteca Central - Ramal 4102)
Serviço: API REST Backend - Módulo Empréstimos (biblioteca-api)
Sintoma: HTTP 504 Gateway Timeout ao tentar renovar empréstimos no balcão.

TESTES REALIZADOS NO N1:
- Conexão local de rede OK;
- Endpoint GET /livros/busca respondendo normalmente (HTTP 200 OK);
- Endpoint POST /emprestimos/renovar retornando HTTP 504 Timeout após 60s;
- Evidência 1 coletada (log HTTP sanitizado).

ALÇADA & SEGURANÇA:
- Nenhuma alteração foi realizada em servidores ou configurações.
- Usuário orientado a registrar casos urgentes em planilha contingencial.

HIPÓTESE N1: Bloqueio ou travamento no processamento de escrita/banco de dados da API.
AÇÃO SOLICITADA AO N2: Analisar métricas de container/DB e aplicar contorno para liberar o balcão.
PRÓXIMA ATUALIZAÇÃO AO USUÁRIO: 09:50 (SLA de 45 min mantido).
================================================================================
```

### 9.2 Investigação N2 e Identificação da Causa Imediata
Ao assumir o ticket, a equipe N2 analisou os logs de infraestrutura e métricas de desempenho do container Docker `biblioteca-api`. O monitoramento indicou que o pool de conexões com o banco PostgreSQL havia atingido a capacidade máxima (20/20 conexões ativas) e todas as novas requisições entravam em fila de espera até estourarem o tempo limite.

### 9.3 Evidência 2 — Log do Application Server / Database Pool (N2)
```text
2026-11-28T09:28:14.402Z [ERROR] biblioteca-api - dbpool: Pool Connection Exhausted.
  Pool status: Total=20, Active=20, Idle=0, Waiting=45
2026-11-28T09:28:25.105Z [ERROR] biblioteca-api - Express Handler: 
  TimeoutError: ResourceRequest timed out after 30000ms waiting for database connection
    at Pool._acquire (/app/node_modules/generic-pool/lib/Pool.js:241:16)
    at Pool.acquire (/app/node_modules/generic-pool/lib/Pool.js:180:8)
    at Object.getConnection (/app/src/config/database.js:14:22)
2026-11-28T09:29:04.001Z [WARN] nginx-gateway: Upstream timed out (110: Connection timed out) 
  while reading response header from upstream, client: [REDACTED_CLIENT_IP], 
  server: api-biblioteca.senai.br, request: "POST /api/v1/emprestimos/renovar HTTP/1.1"
```
*Descrição da Evidência 2:* Log sanitizado de erro extraído do container da aplicação demonstrando exaustão completa do pool de conexões (Total=20, Active=20, Waiting=45), ocasionando estouro de timeout no Gateway Nginx.

### 9.4 Solução de Contorno (Workaround N2)
Conforme o Procedimento Operacional Padrão **POP-APP-04**, o N2 executou as seguintes medidas contingenciais autorizadas:
1. Reinício controlado (gracioso) do container Docker `biblioteca-api` para derrubar conexões presas e liberar os recursos do PostgreSQL.
2. Expansão temporária da variável de ambiente `DB_POOL_MAX` de 20 para 50 conexões no arquivo de ambiente do container.
3. *Resultado do Contorno:* Às 09:48, o endpoint voltou a responder com tempo médio de resposta de 240ms, liberando imediatamente o atendimento nos balcões da biblioteca.

### 9.5 Escalonamento N2 → N3
Como o reinício de container apenas mitiga o sintoma temporariamente e a exaustão do pool continuaria ocorrendo à medida que novas requisições com exceção fossem processadas, o N2 realizou o escalonamento do chamado para o **N3 (Engenharia de Software)** para correção da causa raiz no código-fonte.

---

## 10. CAUSA RAIZ E GRAU DE CONFIANÇA (N3)

### 10.1 Análise de Causa Raiz pelo N3
A equipe de Engenharia de Software (N3) realizou a inspeção do código-fonte do microserviço no repositório Git. Ao analisar o controller `src/controllers/EmprestimoController.js`, a equipe identificou um **vazamento de conexões (*Connection Leak*)**:

* **Descrição do Bug:** No método `renovarEmprestimo()`, a conexão com o banco de dados é adquirida via `await pool.getConnection()`. No entanto, se o objeto da requisição contivesse uma data de renovação inválida ou regra de negócio violada (ex.: aluno com multa pendente), o código lançava uma exceção dentro do bloco `try { ... }`. 
* Como o comando de liberação da conexão (`connection.release()`) estava posicionado no final do bloco `try`, quando ocorria qualquer erro de validação, a execução saltava diretamente para o bloco `catch`, **encerrando a requisição sem devolver a conexão ao pool**.
* Com a grande quantidade de tentativas de renovação com inconsistências ao longo da manhã, as 20 conexões do pool foram consumidas uma a uma e ficaram presas no banco até esgotarem o limite.

* **Grau de Confiança da Causa Raiz:** **100% (Comprovado por reprodução em ambiente de homologação e análise estática de código).**

### 10.2 Evidência 3 — Git Diff / Inspeção do Código-Fonte (N3)
```diff
--- a/src/controllers/EmprestimoController.js  (v1.2.0 - Com Bug)
+++ b/src/controllers/EmprestimoController.js  (v1.2.1 - Corrigido)
@@ -18,12 +18,15 @@ class EmprestimoController {
     const connection = await pool.getConnection();
     try {
       await connection.beginTransaction();
       const aluno = await AlunoModel.findById(aluno_id, { transaction: connection });
       if (aluno.possuiMultasAtrasadas()) {
         throw new ValidationError("Aluno possui multas pendentes.");
       }
       await EmprestimoModel.estenderPrazo(exemplar_id, { transaction: connection });
       await connection.commit();
-      connection.release(); // BUG: Se disparar exceção acima, esta linha NUNCA é executada!
       return res.status(200).json({ success: true, message: "Renovado com sucesso." });
     } catch (error) {
       await connection.rollback();
       return res.status(error.statusCode || 500).json({ error: error.message });
+    } finally {
+      // FIX DEFINITIVO: Garante que a conexão SEMPRE retorna ao pool, com ou sem erro!
+      if (connection) connection.release();
+    }
   }
 }
```
*Descrição da Evidência 3:* Git Diff sanitizado demonstrando a correção do vazamento de conexões através da inserção do método `connection.release()` no bloco obrigatório `finally`.

---

## 11. SOLUÇÃO DEFINITIVA E PROCEDIMENTO DE MUDANÇA

### 11.1 Plano de Correção e Deploy (Versão v1.2.1)
1. **Desenvolvimento:** Inclusão da cláusula `finally { if (connection) connection.release(); }` no controller de empréstimos.
2. **Homologação e Testes de Carga:** Execução de suíte de testes automatizados com `k6` injetando 200 requisições simultâneas com erros de validação forçados. O pool de conexões manteve-se estável com uso máximo de 4 conexões.
3. **Gerenciamento de Mudança:** Abertura de Requisição de Mudança Emergencial (RDM-2026-104) aprovada pelo CAB (Conselho de Aprovação de Mudanças).
4. **Deploy:** Execução da pipeline CI/CD de publicação da imagem Docker `biblioteca-api:v1.2.1` e ajuste do pool para o valor padrão nominal (`DB_POOL_MAX=20`).

---

## 12. VALIDAÇÃO TÉCNICA E DO USUÁRIO

* **Validação Técnica (N3 / Infra):** Monitoramento contínuo por 30 minutos após o deploy da v1.2.1. Métricas no Grafana confirmaram tempo de resposta p95 em 180ms, com 0 conexões presas e taxa de erro HTTP 5xx em 0%.
* **Validação do Usuário (N1 / Solicitante):** Contato telefônico realizado pelo N1 com o solicitante Marcos Andrade às 16:10.
  * *Relato do Solicitante:* *"Testamos a renovação no balcão com diversos alunos, inclusive casos com pendências de validação. O sistema respondeu instantaneamente e nenhum erro voltou a ocorrer. Tudo normalizado!"*

---

## 13. COMUNICAÇÕES (HISTÓRICO COMPLETO DE MENSAGENS)

### 13.1 Comunicação 1 — Abertura do Chamado (Enviada ao Solicitante às 09:22)
> **Assunto:** [Recebido] Chamado INC-2026-0884 — Indisponibilidade na Renovação de Empréstimos  
> **Olá, Marcos.**  
> Recebemos seu relato sobre a falha (Erro 504) ao renovar livros no balcão da Biblioteca Central.  
> Registramos o chamado **INC-2026-0884** com prioridade **P1 - Crítico**.  
> Nossos técnicos de primeiro nível já identificaram que a falha está concentrada no serviço de comunicação do banco de dados e o caso foi encaminhado para a equipe especializada de infraestrutura.  
> **Orientação temporária:** Recomendamos anotar o código dos alunos e exemplares em planilha contingencial e evitar clicar repetidamente no botão de renovar para não sobrecarregar o sistema.  
> **Próxima atualização:** até às **09:50**.  
> *Atenciosamente, Equipe de Suporte de TI SENAI/SC.*

### 13.2 Comunicação 2 — Atualização de Contorno (Enviada ao Solicitante às 09:50)
> **Assunto:** [Atualização] Chamado INC-2026-0884 — Serviço Restabelecido (Contorno Aplicado)  
> **Olá, Marcos.**  
> Informamos que aplicamos uma solução de contorno temporária no servidor da API REST e a função de renovação no balcão foi restabelecida às 09:48.  
> Pedimos que realize um teste e nos confirme se a operação foi normalizada.  
> Ressaltamos que a equipe de Engenharia de Software (N3) continuará analisando a aplicação durante a tarde para aplicar uma correção definitiva no código-fonte e evitar novas instabilidades.  
> **Próxima atualização:** até às **16:00** (ou logo após a conclusão da manutenção definitiva).  
> *Atenciosamente, Equipe de Suporte de TI SENAI/SC.*

### 13.3 Comunicação 3 — Nota de Transferência Externa / Handoff (Enviada ao time de Engenharia)
> **Para:** Fila N3 — Engenharia de Software  
> **Assunto:** Escalonamento N2->N3: Connection Leak no endpoint POST /emprestimos/renovar  
> **Resumo:** O incidente INC-2026-0884 foi estabilizado temporariamente via reinício do container e elevação de `DB_POOL_MAX=50`. Contudo, observou-se acúmulo contínuo de conexões em estado `WAITING` sem liberação. Solicitamos revisão do código-fonte do controller de empréstimos nos blocos de exceção/try-catch. Evidências 1 e 2 anexadas no ticket.

### 13.4 Comunicação 4 — Encerramento e Validação (Enviada ao Solicitante às 16:15)
> **Assunto:** [Concluído] Chamado INC-2026-0884 — Correção Definitiva Aplicada  
> **Olá, Marcos.**  
> Informamos que o chamado **INC-2026-0884** foi concluído com sucesso.  
> A equipe de Engenharia publicou a versão corrigida da API (`v1.2.1`) às 15:35, solucionando definitivamente a causa do acúmulo de conexões no banco de dados.  
> Conforme sua validação por telefone às 16:10, a renovação nos balcões e no aplicativo está operando com total estabilidade e rapidez.  
> Agradecemos sua colaboração e paciência durante o atendimento!  
> *Atenciosamente, Equipe de Suporte de TI SENAI/SC.*

---

## 14. LIÇÕES APRENDIDAS E ARTIGO DE CONHECIMENTO (KB / POP)

### 14.1 Lições Aprendidas
1. **Tratamento de Exceções em Recursos Críticos:** Todo código de API que gerencie conexões manuais de banco de dados deve obrigatoriamente utilizar blocos `finally` ou gerenciadores de contexto automático (`using`/try-with-resources) para garantir o retorno do recurso ao pool.
2. **Alertas de Exaustão de Pool:** É necessário implementar alertas proativos no Zabbix/Prometheus quando o pool atingir 80% de capacidade por mais de 2 minutos, evitando que o problema chegue ao usuário final como erro 504.

---

### 14.2 Artigo da Base de Conhecimento (KB-3049)

```markdown
# ARTIGO DE BASE DE CONHECIMENTO (KCS) — KB-3049
**Título:** Diagnóstico e Resolução de Vazamento de Conexões (Connection Leak) em APIs REST
**Categoria:** Aplicações Backend / Banco de Dados PostgreSQL
**Data de Publicação:** 28/11/2026 | **Autor:** Equipe de Suporte N3 / N2
**Aplica-se a:** APIs REST Node.js/Java/Python conectadas a bancos relacionais.

---

### 1. SINTOMAS TÍPICOS
* Usuários relatam lentidão extrema seguida de Erro HTTP 504 (Gateway Timeout) ou HTTP 500.
* A API responde normalmente em endpoints de leitura (`GET`), mas trava em endpoints de escrita/atualização (`POST`/`PUT`).
* O log da aplicação exibe mensagens como: `Pool Connection Exhausted` ou `Timeout waiting for database connection`.

### 2. TROUBLESHOOTING E DIAGNÓSTICO RÁPIDO (N1 / N2)
1. **Passo 1 (N1):** Teste o endpoint via `curl` e verifique os cabeçalhos de resposta do Gateway HTTP.
2. **Passo 2 (N2):** Verifique as métricas de conexões ativas no banco de dados com a query:
   `SELECT count(*), state FROM pg_stat_activity GROUP BY state;`
3. **Passo 3 (N2):** Se `active` ou `idle in transaction` estiver no limite máximo do pool (ex.: 20/20), confirma-se a exaustão de conexões.

### 3. PROCEDIMENTO DE CONTORNO TEMPORÁRIO (N2)
1. Executar o reinício gracioso do container da API afetada:
   `docker restart biblioteca-api`
2. Se necessário, aumentar temporariamente a variável do pool no arquivo de ambiente (`DB_POOL_MAX=50`) para suportar a carga enquanto o N3 analisa a causa raiz.

### 4. CORREÇÃO DEFINITIVA (N3)
* Inspecionar o código-fonte e garantir que **TODAS** as conexões adquiridas no pool sejam devolvidas explicitamente no bloco `finally`:
  
  ```javascript
  // Padrão Obrigatório de Código
  const connection = await pool.getConnection();
  try {
    // Lógica da transação...
  } catch (err) {
    // Trata erro...
  } finally {
    if (connection) connection.release(); // Liberação garantida!
  }
  ```

---
**Palavras-Chave:** API REST, HTTP 504, Connection Leak, PostgreSQL, Pool, Docker, Express, Node.js.
```

---

## 15. PENDÊNCIAS E RISCOS RESIDUAIS

| Item Pendente / Risco Residual | Descrição / Impacto | Ação Mitigatória Programada | Responsável / Prazo |
| :--- | :--- | :--- | :--- |
| **Alerta Proativo no Grafana** | Ausência de alarme quando o pool de conexões ultrapassa 80% de ocupação. | Criar regra de alerta no Prometheus/Grafana enviando notificação no Slack da TI. | Equipe de DevOps (02/12/2026) |
| **Revisão de Outros Endpoints** | Risco de haver o mesmo padrão de bug sem `finally` em outros controllers (ex.: devolução de livros). | Executar varredura por análise estática de código (SonarQube) no repositório. | Equipe N3 (05/12/2026) |
| **Baixa Pendência Tecnológica** | Nenhuma pendência aberta que comprometa o funcionamento atual da API de renovação. | Monitoramento preventivo de métricas ativado. | Equipe N2 (Concluído) |
