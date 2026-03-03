# 📚 Documentação do Banco de Dados

---

## 🗂️ Tabela: `aulas`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_aula | INTEGER | PK, AUTO_INCREMENT | NULL |
| horario_inicio | TIME | NOT NULL | NULL |
| horario_fim | TIME | NOT NULL | NULL |

**Primary Key**:
* `(id_aula)`

**Unique Key**:
* `(horario_inicio, horario_fim)`

**Indexes:**:
* `(horario_inicio, horario_fim)`

---

## 🗂️ Tabela: `aulas_ativas`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_aula_ativa | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_aula | INTEGER | NOT NULL | NULL |
| inicio_ativacao | DATE | NULL | NULL |
| fim_ativacao | DATE | NULL | NULL |
| id_semana | INTEGER | NOT NULL | NULL |
| tipo_aula | ENUM | NOT NULL | 'AULA' |

**Primary Key**:
* `(id_aula_ativa)`

**Foreign Key**:
* `id_aula` → `aulas.id_aula`
* `id_semana` → `dias_da_semana.id_semana`

**Indexes:**:
* `(id_aula)`
* `(id_semana)`

**Check Constraint**:
* `chk_aula_ativa_inicio_menor_fim`:
  * (`inicio_ativacao` is null) or (`fim_ativacao` is null) or (`inicio_ativacao` <= `fim_ativacao`)

---

## 🗂️ Tabela: `categorias_de_equipamentos`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_categoria | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_categoria | VARCHAR(100) | NOT NULL | NULL |
| descricao | TEXT | NULL | NULL |

**Primary Key**:
* `(id_categoria)`

**Unique Key**:
* `(nome_categoria)`

**Indexes:**:
* `(nome_categoria)`

---

## 🗂️ Tabela: `dias_da_semana`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_semana | INTEGER | PK | NULL |
| nome_semana | VARCHAR(15) | NOT NULL | NULL |

**Primary Key**:
* `(id_semana)`

**Unique Key**:
* `(nome_semana)`

**Indexes:**:
* `(nome_semana)`

---

## 🗂️ Tabela: `equipamentos`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_equipamento | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_equipamento | VARCHAR(120) | NOT NULL | NULL |
| descricao | TEXT | NULL | NULL |
| id_categoria | INTEGER | NOT NULL | NULL |

**Primary Key**:
* `(id_equipamento)`

**Unique Key**:
* `(nome_equipamento)`

**Foreign Key**:
* `id_categoria` → `categorias_de_equipamentos.id_categoria`

**Indexes:**:
* `(id_categoria)`
* `(nome_equipamento)`

---

## 🗂️ Tabela: `equipamentos_disponibilidade`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_disponibilidade | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_equipamento | INTEGER | NOT NULL | NULL |
| data | DATE | NOT NULL | NULL |
| quantidade_disponivel | INTEGER | NOT NULL | NULL |
| quantidade_reservada | INTEGER | NOT NULL | NULL |
| gerado_em | DATETIME | NOT NULL | NULL |
| atualizado_em | DATETIME | NOT NULL | NULL |

**Primary Key**:
* `(id_disponibilidade)`

**Foreign Key**:
* `id_equipamento` → `equipamentos.id_equipamento`

**Indexes:**:
* `(id_equipamento)`

---

## 🗂️ Tabela: `exibicao_reservas`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_exibicao | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_exibicao_local | INTEGER | NOT NULL | NULL |
| id_exibicao_aula | INTEGER | NOT NULL | NULL |
| exibicao_dia | DATE | NOT NULL | NULL |
| tipo_reserva | ENUM | NOT NULL | 'TEMPORARIA' |

**Primary Key**:
* `(id_exibicao)`

**Unique Key**:
* `(id_exibicao_local, id_exibicao_aula, exibicao_dia)`

**Foreign Key**:
* `id_exibicao_local` → `locais.id_local`
* `id_exibicao_aula` → `aulas_ativas.id_aula_ativa`

**Indexes:**:
* `(id_exibicao_aula)`
* `(id_exibicao_local, id_exibicao_aula, exibicao_dia)`

---

## 🗂️ Tabela: `historicos`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_historico | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_usuario | INTEGER | NULL | NULL |
| tabela | VARCHAR(100) | NULL | NULL |
| categoria | VARCHAR(100) | NULL | NULL |
| data_hora | DATETIME | NOT NULL | NULL |
| message | TEXT | NOT NULL | NULL |
| chave_primaria | TEXT | NOT NULL | NULL |
| observacao | TEXT | NULL | NULL |
| origem | ENUM | NOT NULL | 'SISTEMA' |

**Primary Key**:
* `(id_historico)`

**Foreign Key**:
* `id_usuario` → `usuarios.id_usuario`

**Indexes:**:
* `(id_usuario)`
* `(data_hora)`
* `(tabela)`

---

## 🗂️ Tabela: `locais`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_local | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_local | VARCHAR(100) | NOT NULL | NULL |
| descrição | TEXT | NULL | NULL |
| disponibilidade | ENUM | NOT NULL | 'DISPONIVEL' |
| tipo | ENUM | NOT NULL | 'LABORATORIO' |

**Primary Key**:
* `(id_local)`

**Unique Key**:
* `(nome_local)`

**Indexes:**:
* `(nome_local)`

---

## 🗂️ Tabela: `movimentacoes_equipamento`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_movimentacao | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_equipamento | INTEGER | NOT NULL | NULL |
| tipo | ENUM | NOT NULL | NULL |
| quantidade | INTEGER | NOT NULL | NULL |
| data_registro | DATETIME | NOT NULL | NULL |
| id_funcionario | INTEGER | NOT NULL | NULL |
| id_responsavel | INTEGER | NULL | NULL |
| observacao | TEXT | NULL | NULL |

**Primary Key**:
* `(id_movimentacao)`

**Foreign Key**:
* `id_equipamento` → `equipamentos.id_equipamento`
* `id_funcionario` → `pessoas.id_pessoa`
* `id_responsavel` → `pessoas.id_pessoa`

**Indexes:**:
* `(id_equipamento)`
* `(id_funcionario)`
* `(id_responsavel)`

---

## 🗂️ Tabela: `permissoes`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_permissao_usuario | INTEGER | PK | NULL |
| permissao | INTEGER | NOT NULL | NULL |

**Primary Key**:
* `(id_permissao_usuario)`

**Foreign Key**:
* `id_permissao_usuario` → `usuarios.id_usuario`

---

## 🗂️ Tabela: `pessoas`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_pessoa | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_pessoa | VARCHAR(100) | NOT NULL | NULL |
| email_pessoa | VARCHAR(100) | NULL | NULL |
| alias | VARCHAR(100) | NULL | NULL |

**Primary Key**:
* `(id_pessoa)`

---

## 🗂️ Tabela: `reservas_auditorios`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_reserva_auditorio | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_responsavel | INTEGER | NOT NULL | NULL |
| id_reserva_local | INTEGER | NOT NULL | NULL |
| id_reserva_aula | INTEGER | NOT NULL | NULL |
| dia_reserva | DATE | NOT NULL | NULL |
| status_reserva | ENUM | NOT NULL | 'AGUARDANDO' |
| id_autorizador | INTEGER | NULL | NULL |
| observação_responsavel | TEXT | NULL | NULL |
| observação_autorizador | TEXT | NULL | NULL |

**Primary Key**:
* `(id_reserva_auditorio)`

**Unique Key**:
* `(id_responsavel, id_reserva_local, id_reserva_aula, dia_reserva)`

**Foreign Key**:
* `id_responsavel` → `pessoas.id_pessoa`
* `id_reserva_local` → `locais.id_local`
* `id_reserva_aula` → `aulas_ativas.id_aula_ativa`
* `id_autorizador` → `pessoas.id_pessoa`

**Indexes:**:
* `(id_autorizador)`
* `(id_reserva_aula)`
* `(id_reserva_local)`
* `(id_responsavel, id_reserva_local, id_reserva_aula, dia_reserva)`

---

## 🗂️ Tabela: `reservas_equipamentos`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_reserva | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_reserva_aula | INTEGER | NOT NULL | NULL |
| id_reserva_responsavel | INTEGER | NOT NULL | NULL |
| data_reserva | DATE | NOT NULL | NULL |
| criado_em | DATETIME | NOT NULL | NULL |

**Primary Key**:
* `(id_reserva)`

**Foreign Key**:
* `id_reserva_aula` → `aulas_ativas.id_aula_ativa`
* `id_reserva_responsavel` → `pessoas.id_pessoa`

**Indexes:**:
* `(id_reserva_aula)`
* `(id_reserva_responsavel)`

---

## 🗂️ Tabela: `reservas_equipamentos_items`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_item | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_reserva | INTEGER | NOT NULL | NULL |
| id_equipamento | INTEGER | NOT NULL | NULL |
| quantidade | INTEGER | NOT NULL | NULL |

**Primary Key**:
* `(id_item)`

**Unique Key**:
* `(id_reserva, id_equipamento)`

**Foreign Key**:
* `id_reserva` → `reservas_equipamentos.id_reserva`
* `id_equipamento` → `equipamentos.id_equipamento`

**Indexes:**:
* `(id_equipamento)`
* `(id_reserva, id_equipamento)`

---

## 🗂️ Tabela: `reservas_fixas`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_reserva_fixa | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_reserva_semestre | INTEGER | NOT NULL | NULL |
| id_responsavel | INTEGER | NULL | NULL |
| id_responsavel_especial | INTEGER | NULL | NULL |
| id_reserva_local | INTEGER | NOT NULL | NULL |
| id_reserva_aula | INTEGER | NOT NULL | NULL |
| finalidade_reserva | ENUM | NOT NULL | 'GRADUACAO' |
| observacoes | TEXT | NULL | NULL |
| descricao | VARCHAR(100) | NULL | NULL |

**Primary Key**:
* `(id_reserva_fixa)`

**Unique Key**:
* `(id_reserva_local, id_reserva_aula, id_reserva_semestre)`

**Foreign Key**:
* `id_reserva_semestre` → `semestres.id_semestre`
* `id_responsavel` → `pessoas.id_pessoa`
* `id_responsavel_especial` → `usuarios_especiais.id_usuario_especial`
* `id_reserva_local` → `locais.id_local`
* `id_reserva_aula` → `aulas_ativas.id_aula_ativa`

**Indexes:**:
* `(id_reserva_aula)`
* `(id_reserva_semestre)`
* `(id_responsavel)`
* `(id_responsavel_especial)`
* `(id_reserva_local, id_reserva_aula, id_reserva_semestre)`

---

## 🗂️ Tabela: `reservas_temporarias`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_reserva_temporaria | INTEGER | PK, AUTO_INCREMENT | NULL |
| inicio_reserva | DATE | NOT NULL | NULL |
| fim_reserva | DATE | NOT NULL | NULL |
| id_responsavel | INTEGER | NULL | NULL |
| id_responsavel_especial | INTEGER | NULL | NULL |
| id_reserva_local | INTEGER | NOT NULL | NULL |
| id_reserva_aula | INTEGER | NOT NULL | NULL |
| finalidade_reserva | ENUM | NOT NULL | 'GRADUACAO' |
| observacoes | TEXT | NULL | NULL |
| descricao | VARCHAR(100) | NULL | NULL |

**Primary Key**:
* `(id_reserva_temporaria)`

**Foreign Key**:
* `id_responsavel` → `pessoas.id_pessoa`
* `id_responsavel_especial` → `usuarios_especiais.id_usuario_especial`
* `id_reserva_local` → `locais.id_local`
* `id_reserva_aula` → `aulas_ativas.id_aula_ativa`

**Indexes:**:
* `(id_reserva_aula)`
* `(id_reserva_local)`
* `(id_responsavel)`
* `(id_responsavel_especial)`

**Check Constraint**:
* `chk_reserva_inicio_menor_fim`:
  * `inicio_reserva` <= `fim_reserva`

---

## 🗂️ Tabela: `semestres`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_semestre | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_semestre | VARCHAR(100) | NOT NULL | NULL |
| data_inicio | DATE | NOT NULL | NULL |
| data_fim | DATE | NOT NULL | NULL |
| data_inicio_reserva | DATE | NOT NULL | NULL |
| data_fim_reserva | DATE | NOT NULL | NULL |
| dias_de_prioridade | INTEGER | NOT NULL | NULL |

**Primary Key**:
* `(id_semestre)`

**Unique Key**:
* `(data_inicio, data_fim)`
* `(data_inicio_reserva, data_fim_reserva)`
* `(nome_semestre)`

**Indexes:**:
* `(data_inicio, data_fim)`
* `(data_inicio_reserva, data_fim_reserva)`
* `(nome_semestre)`

---

## 🗂️ Tabela: `situacoes_das_reservas`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_situacao | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_situacao_local | INTEGER | NOT NULL | NULL |
| id_situacao_aula | INTEGER | NOT NULL | NULL |
| situacao_dia | DATE | NOT NULL | NULL |
| situacao_chave | ENUM | NOT NULL | 'NAO_PEGOU_A_CHAVE' |
| tipo_reserva | ENUM | NOT NULL | 'FIXA' |

**Primary Key**:
* `(id_situacao)`

**Unique Key**:
* `(id_situacao_local, id_situacao_aula, situacao_dia, tipo_reserva)`

**Foreign Key**:
* `id_situacao_local` → `locais.id_local`
* `id_situacao_aula` → `aulas_ativas.id_aula_ativa`

**Indexes:**:
* `(id_situacao_aula)`
* `(id_situacao_local, id_situacao_aula, situacao_dia, tipo_reserva)`

---

## 🗂️ Tabela: `turnos`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_turno | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_turno | VARCHAR(50) | NOT NULL | NULL |
| horario_inicio | TIME | NOT NULL | NULL |
| horario_fim | TIME | NOT NULL | NULL |

**Primary Key**:
* `(id_turno)`

**Unique Key**:
* `(nome_turno)`
* `(horario_inicio, horario_fim)`

**Indexes:**:
* `(nome_turno)`
* `(horario_inicio, horario_fim)`

---

## 🗂️ Tabela: `usuarios`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_usuario | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_pessoa | INTEGER | NOT NULL | NULL |
| tipo_pessoa | VARCHAR(50) | NOT NULL | NULL |
| situacao_pessoa | VARCHAR(50) | NOT NULL | NULL |
| grupo_pessoa | VARCHAR(50) | NULL | NULL |

**Primary Key**:
* `(id_usuario)`

**Foreign Key**:
* `id_pessoa` → `pessoas.id_pessoa`

**Indexes:**:
* `(id_pessoa)`

---

## 🗂️ Tabela: `usuarios_especiais`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_usuario_especial | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_usuario_especial | VARCHAR(100) | NOT NULL | NULL |

**Primary Key**:
* `(id_usuario_especial)`

**Unique Key**:
* `(nome_usuario_especial)`

**Indexes:**:
* `(nome_usuario_especial)`

## ✅ 📌 Observações gerais
* ✅ Engine: InnoDB
* ✅ Charset: utf8mb4
* ✅ Collation: utf8mb4_0900_ai_ci (or utf8mb4_general_ci for mysql 5.7)


    