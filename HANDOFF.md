# HANDOFF — Notificação Automática de Pagamentos a Fornecedores (SAP HCB)

> Fonte principal de contexto operacional entre sessões do Claude Code.
> Última actualização: **2026-12-08** (estado validado no DEV e no QAS via ARC-1 nesta data).

---

## A. Project Overview

| Item | Valor |
|---|---|
| Projecto | Notificação automática de pagamentos a fornecedores (PAY_NOTIF) |
| Organização | Hidroeléctrica de Cahora Bassa (HCB) |
| Sistema | SAP ECC 6.0 EHP7 (SAP_BASIS 7.40), mandante 010. DEV = `vhhdbcbdci` (SID CBD); QAS = `vhhdbcbqci` |
| Objectivo | Enviar e-mail ao fornecedor quando o banco confirma o pagamento F110 (PAIN.002 importado no BCM) |
| Problema | Os fornecedores pediam comprovativos manualmente; Finanças e Procurement respondiam caso a caso |
| Tecnologias | ABAP OO (compatível com 7.40, sem `VALUE #`/`@`), BAdI clássica-nova (spot), tRFC, CL_BCS/SAPconnect, abapGit, Git/GitHub |

**Arquitectura (fluxo validado em DEV):**

```
RBNK_IMPORT_PAYM_STATUS_REPORT
 └ CL_BNK_PROCESS_PAIN002=>PROCESS_PAIN002 → proxy CL_BNK_CPAY_ORD_NOTIFICATION (SET UPDATE TASK LOCAL)
    └ CL_BNK_PROC_STATUS->PROCESS → STORE( ) → ALERT( )
       └ BNK_API_XST_TO_IST lê TBNK_XST_2_IST-ALRT_CAT
          └ se ALRT_CAT = 'ZFI_PAY_NOTIF' → BAdI BNK_BADI_PAYM_ALRT (spot BNK_BADI_PAYM_STAT_ALRT)
             └ ZCL_IF_EX_BNK_PAYM_ALRT~SEND_ALERT (impl. Z_BNK_BADI_PAYM_ALRT, filtro ZFI_PAY_NOTIF)
                └ ZCL_FI_PAY_NOTIFY=>REGISTER_FROM_BADI → INSERT ZFI_PAY_NOTIF (PENDING), mesma LUW do BCM
                   └ CALL FUNCTION 'ZFI_PAY_NOTIFY_SEND' IN BACKGROUND TASK DESTINATION 'NONE'
COMMIT WORK (fim do programa standard) → tRFC → ZCL_FI_PAY_NOTIFY->PROCESS_BATCH
 └ estado BCM do item (IBC17 aceite / IBC19 rejeitado) → REGUH/REGUP/LFA1/ADR6 → ZCL_FI_PAY_NOTIFY_MAIL (CL_BCS) → SOST
Job ZFI_PAY_NOTIFY_JOB (programa ZFI_PAY_NOTIFY, modo Processar) → rede de segurança para PENDING/ERROR
```

---

## B. Current Project State

**Estado:** desenvolvimento concluído e validado em DEV. Transporte importado no QAS. **Testes em QAS ainda não começaram** e PRD não foi iniciado.

| Funcionalidade | Estado | Evidência |
|---|---|---|
| Registo via BAdI na importação PAIN.002 | ✅ Concluído (DEV) | Debugger: lote 68, item 1, `PAIN_ACSP`, `FLT_VAL = ZFI_PAY_NOTIF` |
| Envio automático (tRFC + CL_BCS) | ✅ Concluído (DEV) | E-mail recebido; também com ficheiro de vários pagamentos (4 × `SX_OBJECTS_SEND` na SM58, sem dumps) |
| Idempotência (chave lote + item) | ✅ Implementado | Não testado com reimportação |
| Programa monitor/reprocessamento `ZFI_PAY_NOTIFY` | ✅ Implementado | Modo *Processar* testado em DEV; *Reenviar* e *Registar* não testados |
| Transporte workbench CBDK918123 | ✅ Libertado e importado no QAS | Todos os objectos existem no QAS e passam no syntax check (2026-12-08) |
| Customizing CBDK918127 (`TBNK_XST_2_IST`) | ✅ Importado no QAS | QAS: `HCB/SB/PAIN_ACSP` com `ZFI_PAY_NOTIF`; `PAIN_ACTC` sem categoria |
| Categoria de alerta `ZFI_PAY_NOTIF` (ALRTCATDEF) | ⚠️ Não validado | O utilizador diz que está numa ordem; não está na CBDK918123 |
| Configuração QAS (STVARV, job, SCOT) | ❌ Pendente | `TVARVC` no QAS sem nenhuma `ZFI_PAY_NOTIF_*`; `ZFI_PAY_NOTIF` vazia |
| Testes de aceitação QAS | ❌ Pendente | — |
| PRD | ❌ Não iniciado | — |

Não é atribuída uma percentagem de progresso.

---

## C. Work Completed (sessão 2026-11-18 → 2026-12-08)

1. **Diagnóstico BCM** (só leitura via ARC-1): seguida a cadeia de chamadas do `RBNK_IMPORT_PAYM_STATUS_REPORT` até `CL_BNK_PROC_STATUS->ALERT`. A BAdI só é chamada se `TBNK_XST_2_IST-ALRT_CAT` estiver preenchido; era por isso que o breakpoint inicial nunca parava.
2. **Análise do mapeamento** (`Tabelas/TBNK_XST_2_IST.XLSX`, banco SB): `PAIN_ACSC→BRS` (invertido), `PAIN_ACTC/ACSP/ACCP→BAC`. **Decisão: o mapeamento não é alterado** e o gatilho passa a ser o código externo `PAIN_ACSP`.
3. **Implementação** das classes, do programa e do FM (ficheiros na secção F), com abaplint e syntax check limpos no SAP.
4. **Repositório abapGit + GitHub** (`https://github.com/amigy85/ZFI_FI_PAY_NOTIFY-`, público por decisão do utilizador), pull para o pacote `ZFI_PAY_NOTIF` em DEV.
5. **Testes em DEV:** envio manual e automático, um pagamento e vários pagamentos.
6. **Documentação:** `IMPLEMENTACAO.md` (guia técnico) e o documento Claude Docs "Notificação de Pagamentos — Passos pós-transporte QAS e PRD": https://claude.ai/artifact/BqbqfdknBMKZzpSaF7Bduw
7. **Transporte:** CBDK918123 (workbench) e CBDK918127 (customizing) libertadas pelo utilizador e importadas no QAS (confirmado por leitura no QAS).

---

## D. Architecture & Technical Decisions

| Decisão | Justificação |
|---|---|
| Ponto de integração = BAdI `BNK_BADI_PAYM_ALRT` (via `ALERT` em `STORE`) | Corre depois de o BCM gravar o estado, por item, na mesma LUW. A BAdI CPON e a split PSR não servem para isto |
| Reutilizar a implementação **existente** `Z_BNK_BADI_PAYM_ALRT` / `ZCL_IF_EX_BNK_PAYM_ALRT` (pacote `ZFI`) | Já estava activa; só se acrescentou o filtro `ZFI_PAY_NOTIF` |
| Mapeamento BCM **não** alterado; gatilho = `PAIN_ACSP` | Decisão HCB 2026-11-18. Como `PAIN_ACTC` também leva a BAC/IBC17, o código filtra pelo código externo (`IS_TRIGGER_STSCD`, STVARV `ZFI_PAY_NOTIF_STSCD`, por defeito `PAIN_ACSP`) |
| A BAdI só regista e nunca envia nem levanta excepções (`CATCH cx_root`) | Uma falha de e-mail não pode afectar o BCM nem os pagamentos |
| INSERT na mesma LUW do BCM + tRFC `IN BACKGROUND TASK` | Consistência: se o BCM fizer rollback, não fica registo nem envio |
| Elegibilidade decidida no envio (estado BCM real do item) | Os estados ao nível do grupo registam todos os itens; os rejeitados ficam `CANCELLED` |
| Claim optimista `UPDATE ... WHERE status = <anterior>` | Evita envios duplicados entre o tRFC e o job |
| Ligação item→REGUH por `LAUFD/LAUFI` e, em alternativa, `LAUFD_O/LAUFI_O` | Não foi confirmado qual dos dois coincide com a REGUH |
| E-mail do endereço geral (ADR6, `PERSNUMBER` vazio, sem `FLG_NOUSE`, o padrão primeiro) | Regra provisória do dossier §11/§16 |
| Corpo HTML com entidades (`&eacute;`), assunto com acentos | Robusto mesmo se o sistema não for Unicode |
| Pacote SAP real = `ZFI_PAY_NOTIF` (não `ZFI_FI_PAY_NOTIFY`); tabela, domínio e FUGR em `ZFI` | Criado assim pelo utilizador |

**Contratos:**
- `ZCL_FI_PAY_NOTIFY=>REGISTER_FROM_BADI( iv_batch_no TYPE bnk_com_btch_no, iv_item_no TYPE bnk_com_btch_cnt, iv_stscd TYPE bnk_com_stscd )`. `ITEM_NO` inicial = todos os itens do lote; `STSCD` inicial = registo manual (sempre permitido).
- FM `ZFI_PAY_NOTIFY_SEND` (RFC, `IV_BATCH_NO TYPE BNK_COM_BTCH_NO` por valor), sem `COMMIT` explícito.
- APIs standard usadas: `CL_BNK_PROC_BATCH=>S_INSTANCE( )->READ( )`, `BNK_API_GET_STATUS` (`E_TAB_SYS_STAT-SYS_STAT`), `CL_BCS`, `CL_DOCUMENT_BCS`, `CL_CAM_ADDRESS_BCS`.

**Configuração STVARV:**

| Variável | Tipo | Uso |
|---|---|---|
| `ZFI_PAY_NOTIF_ACTIVE` | P | `X` liga a solução; vazio desliga sem transporte |
| `ZFI_PAY_NOTIF_SENDER` | P | Remetente (DEV: `NO-REPLY@HCB.CO.MZ`) |
| `ZFI_PAY_NOTIF_TEST_RCPT` | P | Redirige todos os envios. **Vazio em PRD** |
| `ZFI_PAY_NOTIF_STSCD` | S | `I EQ PAIN_ACSP` (no `LOW` só `PAIN_ACSP`) |

---

## E. Business Rules & Requirements

1. Notificar só pagamentos com confirmação bancária: código `PAIN_ACSP` **e** item em `IBC17` sem `IBC19`.
2. `PAIN_ACTC` (aceitação técnica) **nunca** dispara, mesmo com a categoria posta por engano.
3. Uma notificação por instrução (`BATCH_NO + ITEM_NO`); reenvio só no modo *Reenviar* (`S_TCODE = ZFI_PAY_NOTIF_MON`).
4. Sem e-mail válido → `NO_EMAIL`; o pagamento não é afectado.
5. Excluídos: pagamentos HCM (`LAUFI+5(1) = 'P'`) e sem `LIFNR`.
6. Estados `ZFI_PAY_NOTIF-STATUS`: `PENDING`, `PROCESS`, `SENT`, `ERROR`, `NO_EMAIL`, `CANCELLED`.
7. Montante = `REGUH-RWBTR` (valor absoluto); data = `REGUH-ZALDT`; documentos = REGUP (`SHKZG = 'S'` com sinal negativo).
8. **Risco aceite:** `ACSP` é "liquidação em curso". Um `RJCT` posterior chega depois de o e-mail ter sido enviado.

---

## F. Important Files & Directories

| Caminho | Responsabilidade |
|---|---|
| `Dossier_Tecnico_Notificacoes_Pagamentos_SAP_HCB.md` | Dossier funcional/técnico original (requisitos, estados PAIN.002) |
| `IMPLEMENTACAO.md` | Guia técnico: diagnóstico, mapeamento, objectos, customizing, testes (secção 5 com o estado de 2026-11-19) |
| `.abapgit.xml` | abapGit: língua `P`, `/src/`, `PREFIX` |
| `.gitattributes` / `.gitignore` | Força LF (o abapGit exige-o); exclui `Tabelas/` |
| `src/zcl_fi_pay_notify.clas.abap` | Orquestração: registo, claim, processamento, reenvio, STVARV |
| `src/zcl_fi_pay_notify_data.clas.abap` | Lote BCM, estado do item, REGUH/REGUP, LFA1/ADR6, validação de e-mail |
| `src/zcl_fi_pay_notify_mail.clas.abap` | E-mail HTML e envio via CL_BCS |
| `src/zcx_fi_pay_notify.clas.abap` | Excepção (`CATEGORY 40`, construtor com `iv_text`) |
| `src/zfi_pay_notify.prog.abap` | Programa: Processar / Monitor / Reenviar / Registar lote |
| `src/*.xml`, `src/package.devc.xml` | Metafiles abapGit (com BOM) |
| `manual/zcl_if_ex_bnk_paym_alrt.clas.abap` | `SEND_ALERT` de referência (sem `BREAK`); classe do pacote `ZFI`, fora do abapGit |
| `manual/zfi_pay_notify_send.func.abap` | Código do FM RFC (criado à mão na SE37; fora do abapGit) |
| `Tabelas/*.XLSX` | Exportações de DEV (`TBNK_XST_2_IST`, `SALRTCAT`), não versionadas |
| Memória Claude: `C:\Users\aassane\.claude\projects\C--ABAP-CODE-PAY-NOTIF\memory\` | `hcb-bcm-pay-notif-project.md`, `abapgit-abap-files-no-bom.md` |

**Objectos SAP (DEV e QAS):** `ZFI_PAY_NOTIF` (tabela), `ZFI_PAY_NOTIF_STATUS` (domínio/elemento), `ZCL_FI_PAY_NOTIFY*`, `ZCX_FI_PAY_NOTIFY`, `ZFI_PAY_NOTIFY`, FUGR `ZFI_PAY_NOTIF` / FM `ZFI_PAY_NOTIFY_SEND`, ENHO `Z_BNK_BADI_PAYM_ALRT`, `ZCL_IF_EX_BNK_PAYM_ALRT`.

---

## G. Issues & Troubleshooting

| Problema | Causa | Solução | Estado |
|---|---|---|---|
| Breakpoint em `SEND_ALERT` nunca parava | `TBNK_XST_2_IST-ALRT_CAT` vazio | Categoria `ZFI_PAY_NOTIF` + filtro na implementação | Resolvido |
| SPRO: "Entrada ZFI_PAY_NOTIF não existente em SALRTCAT" | A categoria não existia | Criada na ALRTCATDEF | Resolvido |
| Pull abapGit: "instrução `﻿*&---` não prevista" | BOM nos `.abap`; a skill abapgit-metafiles manda pôr BOM em tudo | BOM removido dos `.abap` (commit `3360e7d`); os `.xml` mantêm BOM | Resolvido. **Não usar `check --fix` da skill nos `.abap`** |
| `ZCL_FI_PAY_NOTIFY` com 6 erros de sintaxe | Faltavam campos na tabela (`SENT_AT`, `CREATED_AT/BY`, `CHANGED_AT/BY`) | O utilizador acrescentou-os na SE11 | Resolvido |
| STVARV `STSCD` com `LOW = "I EQ PAIN_ACSP"` | Erro de preenchimento | Corrigido para `PAIN_ACSP` (DEV) | Resolvido em DEV |
| Primeiro teste: linha `PENDING` sem mensagem | O tRFC não correu (causa provável: FM sem *capacidade remota*; **não confirmada**) | *Processar* manual; depois o envio automático passou a funcionar | Resolvido |
| SM58 com `SX_OBJECTS_SEND` "em execução" | Fila normal do envio imediato (1 entrada por e-mail) | Nenhuma | Normal |
| **`BREAK cai-s2` no `SEND_ALERT` em DEV e QAS** | Voltou a ser posto depois da validação de 2026-11-19 | **Remover antes de PRD** | ❌ Aberto |
| ARC-1 QAS HTTP 401 (2026-12-03) | Credenciais; o ARC-1 bloqueia até ser reiniciado | Credenciais corrigidas; a ligação funcionou a 2026-12-08 | Resolvido |
| Ordens de customizing não visíveis via ARC-1 (DEV) | A API ADT só lista workbench; `allowDataPreview=false` em DEV | Verificar na SE10 ou por captura de ecrã | Limitação |

---

## H. Testing & Validation

| Teste | Sistema | Resultado |
|---|---|---|
| abaplint (regras on-prem) | Local | Sem erros de sintaxe próprios |
| Syntax check de todos os objectos | DEV e QAS (2026-12-08) | OK (só avisos de ABAP Doc) |
| BAdI disparada pela importação | DEV | OK (lote 68, item 1) |
| Envio manual (*Processar*) | DEV | OK, e-mail recebido |
| Envio automático (tRFC) | DEV | OK |
| Ficheiro com vários pagamentos | DEV | OK (4 e-mails, sem dumps na ST22) |
| Cenários QAS 1–11 (doc pós-transporte, secção 4) | QAS | ❌ Não executados |

**Riscos:** e-mails para fornecedores reais se `TEST_RCPT` ficar vazio fora de PRD ou preenchido em PRD; volume da SM58 em execuções F110 grandes; `RJCT` depois de `ACSP`.

---

## I. Current Blockers & Risks

1. **`BREAK cai-s2` em `ZCL_IF_EX_BNK_PAYM_ALRT~SEND_ALERT`** (DEV e QAS). Bloqueia o transporte para PRD.
2. **QAS sem STVARV:** a solução está inactiva no QAS até criar as 4 variáveis.
3. **Cobertura de bancos:** o QAS mostra também os bancos `BCI` e `BIM`, com códigos próprios (`BCI`: `PAIN_ACSP→BAC`, `PAIN_0000→BAC`; `BIM`: `PAIN_APRV→BAC`), **sem categoria**. Hoje só os pagamentos pelo banco `SB` são notificados. Decisão de negócio pendente. Para cobrir outro banco é preciso categoria no SPRO **e** acrescentar o código ao `ZFI_PAY_NOTIF_STSCD`.
4. **Categoria de alerta:** em que ordem foi transportada? Não validado.
5. **Transacção `ZFI_PAY_NOTIF_MON`:** não confirmado que exista. O modo *Reenviar* depende dela (`S_TCODE`).
6. **SCOT / relay** do QAS e PRD para `NO-REPLY@HCB.CO.MZ`: não validado.
7. ARC-1 é só de leitura. Escritas, libertações e importações são feitas pelo utilizador.

---

## J. Next Steps — PRIORITIZED

**P0**
1. **Remover `BREAK cai-s2`** de `ZCL_IF_EX_BNK_PAYM_ALRT~SEND_ALERT` em DEV, numa nova ordem, e transportar para o QAS. *Concluído quando* o SAPRead do método no QAS não tiver `BREAK` (referência: `manual/zcl_if_ex_bnk_paym_alrt.clas.abap`).
2. **Criar a STVARV no QAS** (secção D; `TEST_RCPT` = caixa de teste). *Concluído quando* a `TABLE_QUERY TVARVC NAME STARTS_WITH ZFI_PAY_NOTIF` no QAS devolver 4 linhas.

**P1**
3. Configurar no QAS o SCOT, o job `ZFI_PAY_NOTIFY_JOB` (modo *Processar*, máx. 3 tentativas, de hora a hora) e as autorizações (`S_RFC` no grupo `ZFI_PAY_NOTIF`).
4. Executar os testes de aceitação QAS 1–11 do documento pós-transporte. *Concluído quando* a tabela de testes tiver resultado e evidência em cada linha.
5. Decidir com Finanças/Tesouraria a cobertura dos bancos `BCI`/`BIM` (secção I.3).
6. Confirmar ou criar a transacção `ZFI_PAY_NOTIF_MON` (SE93 → `ZFI_PAY_NOTIFY`) e a ordem da categoria de alerta.

**P2**
7. Transporte para PRD e arranque, segundo a secção 5 do documento pós-transporte: importar com `ACTIVE` vazio, `TEST_RCPT` vazio, ligar no arranque.
8. Monitorização nas duas primeiras semanas (secção 6 do documento).

**P3**
9. Tornar o envio imediato configurável (`set_send_immediately`) para usar o job da SCOT `RSCONN01` com volumes grandes.
10. Confirmar a regra de e-mail com vários endereços e a ligação `LAUFD/LAUFD_O`. Opcional: montante confirmado a partir de `BNK_XSTAT_TX`.
11. Limpar os avisos de ABAP Doc (cosméticos).

---

## K. Immediate Next Action

**Objectivo:** desbloquear os testes no QAS.

1. Ler este ficheiro e a secção 3 do documento pós-transporte (link na secção C).
2. Pedir ao utilizador que remova o `BREAK cai-s2` em DEV (SE24), grave numa nova ordem e transporte. Verificar no QAS com `mcp__arc-1-qas__SAPRead` (`CLAS`, `ZCL_IF_EX_BNK_PAYM_ALRT`, `method = IF_EX_BNK_PAYM_ALRT~SEND_ALERT`).
3. Pedir ao utilizador que crie a STVARV no QAS e verificar com `TABLE_QUERY` em `TVARVC` (a pré-visualização de dados funciona no QAS).
4. Acompanhar o cenário QAS 1 com um lote novo `PAIN_ACSP` do banco SB e verificar a `ZFI_PAY_NOTIF` por `TABLE_QUERY`.

**Resultado esperado:** primeira linha `SENT` no QAS, com o e-mail recebido na caixa de teste.

---

## L. Instructions for the Next Claude Code Session

- Ler **integralmente** este HANDOFF.md antes de qualquer trabalho.
- Validar no sistema antes de afirmar: DEV = `mcp__arc-1__*` (sem pré-visualização de dados), QAS = `mcp__arc-1-qas__*` (com pré-visualização). Ambos só de leitura.
- Respeitar as decisões da secção D. Em particular, **não** propor alterar o mapeamento BCM e **não** remover o filtro `IS_TRIGGER_STSCD`.
- Não repetir trabalho concluído (secções B e C). Não reverter código sem justificação.
- Ficheiros `.abap` para abapGit **sem BOM** (os `.xml` com BOM, LF em tudo).
- Commits: terminar com `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Fazer push só com autorização do utilizador (remoto público).
- Não deixar e-mails irem para fornecedores reais fora de PRD: confirmar `ZFI_PAY_NOTIF_TEST_RCPT`.
- Responder em português europeu (o utilizador escreve em PT).
- Actualizar este ficheiro sempre que o estado mudar.

---

## Histórico de sessões

| Data | Resumo |
|---|---|
| 2026-11-18 | Diagnóstico BCM, desenho, implementação, repositório abapGit/GitHub, pull em DEV, correcções (BOM, campos da tabela) |
| 2026-11-19 | Testes DEV (manual, automático, vários pagamentos); documento pós-transporte; fecho do desenvolvimento |
| 2026-12-03 | Preparação do transporte: análise da CBDK918123; QAS sem acesso (401) |
| 2026-12-07 | Explicação do reprocessamento de lotes (*Registar* / *Reenviar* / *Processar*) |
| 2026-12-08 | Validação: CBDK918123 e CBDK918127 importadas no QAS; achados `BREAK`, STVARV em falta no QAS, bancos BCI/BIM; criação deste HANDOFF |
