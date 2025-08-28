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

**Unique Key**:
* `(id_aula, id_semana, tipo_aula)`

**Foreign Key**:
* `id_aula` → `aulas.id_aula`
* `id_semana` → `dias_da_semana.id_semana`

**Indexes:**:
* `(id_semana)`
* `(id_aula, id_semana, tipo_aula)`

**Check Constraint**:
* `chk_aula_ativa_inicio_menor_fim`:
  * (`inicio_ativacao` is null) or (`fim_ativacao` is null) or (`inicio_ativacao` <= `fim_ativacao`)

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

## 🗂️ Tabela: `laboratorios`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_laboratorio | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_laboratorio | VARCHAR(100) | NOT NULL | NULL |
| descrição | TEXT | NULL | NULL |
| disponibilidade | ENUM | NOT NULL | 'DISPONIVEL' |
| tipo | ENUM | NOT NULL | 'LABORATORIO' |

**Primary Key**:
* `(id_laboratorio)`

**Unique Key**:
* `(nome_laboratorio)`

**Indexes:**:
* `(nome_laboratorio)`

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
| alias | VARCHAR(100) | NULL | NULL |
| email_pessoa | VARCHAR(100) | NULL | NULL |

**Primary Key**:
* `(id_pessoa)`

---

## 🗂️ Tabela: `reservas_fixas`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_reserva_fixa | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_responsavel | INTEGER | NULL | NULL |
| id_responsavel_especial | INTEGER | NULL | NULL |
| tipo_responsavel | INTEGER | NOT NULL | NULL |
| id_reserva_laboratorio | INTEGER | NOT NULL | NULL |
| id_reserva_aula | INTEGER | NOT NULL | NULL |
| id_reserva_semestre | INTEGER | NOT NULL | NULL |
| tipo_reserva | ENUM | NOT NULL | 'GRADUACAO' |
| observacoes | TEXT | NULL | NULL |
| descricao | VARCHAR(100) | NULL | NULL |

**Primary Key**:
* `(id_reserva_fixa)`

**Unique Key**:
* `(id_reserva_laboratorio, id_reserva_aula, id_reserva_semestre)`

**Foreign Key**:
* `id_responsavel` → `pessoas.id_pessoa`
* `id_responsavel_especial` → `usuarios_especiais.id_usuario_especial`
* `id_reserva_laboratorio` → `laboratorios.id_laboratorio`
* `id_reserva_aula` → `aulas_ativas.id_aula_ativa`
* `id_reserva_semestre` → `semestres.id_semestre`

**Indexes:**:
* `(id_reserva_aula)`
* `(id_reserva_semestre)`
* `(id_responsavel)`
* `(id_responsavel_especial)`
* `(id_reserva_laboratorio, id_reserva_aula, id_reserva_semestre)`

**Check Constraint**:
* `check_tipo_responsavel_fixa`:
  * (`tipo_responsavel` = 0) and (`id_responsavel` is not null) and (`id_responsavel_especial` is null)
  * (`tipo_responsavel` = 1) and (`id_responsavel` is null) and (`id_responsavel_especial` is not null)
  * (`tipo_responsavel` = 2) and (`id_responsavel` is not null) and (`id_responsavel_especial` is not null)
* `check_tipo_responsavel_value_fixa`:
  * `tipo_responsavel` in (0,1,2)

---

## 🗂️ Tabela: `reservas_temporarias`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_reserva_temporaria | INTEGER | PK, AUTO_INCREMENT | NULL |
| id_responsavel | INTEGER | NULL | NULL |
| id_responsavel_especial | INTEGER | NULL | NULL |
| tipo_responsavel | INTEGER | NOT NULL | NULL |
| id_reserva_laboratorio | INTEGER | NOT NULL | NULL |
| id_reserva_aula | INTEGER | NOT NULL | NULL |
| inicio_reserva | DATE | NOT NULL | NULL |
| fim_reserva | DATE | NOT NULL | NULL |
| tipo_reserva | ENUM | NOT NULL | 'GRADUACAO' |
| observacoes | TEXT | NULL | NULL |
| descricao | VARCHAR(100) | NULL | NULL |

**Primary Key**:
* `(id_reserva_temporaria)`

**Foreign Key**:
* `id_responsavel` → `pessoas.id_pessoa`
* `id_responsavel_especial` → `usuarios_especiais.id_usuario_especial`
* `id_reserva_laboratorio` → `laboratorios.id_laboratorio`
* `id_reserva_aula` → `aulas_ativas.id_aula_ativa`

**Indexes:**:
* `(id_reserva_aula)`
* `(id_reserva_laboratorio)`
* `(id_responsavel)`
* `(id_responsavel_especial)`

**Check Constraint**:
* `check_tipo_responsavel_temporaria`:
  * (`tipo_responsavel` = 0) and (`id_responsavel` is not null) and (`id_responsavel_especial` is null)
  * (`tipo_responsavel` = 1) and (`id_responsavel` is null) and (`id_responsavel_especial` is not null)
  * (`tipo_responsavel` = 2) and (`id_responsavel` is not null) and (`id_responsavel_especial` is not null)
* `check_tipo_responsavel_value_temporaria`:
  * `tipo_responsavel` in (0,1,2)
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
| id_situacao_laboratorio | INTEGER | NOT NULL | NULL |
| id_situacao_aula | INTEGER | NOT NULL | NULL |
| situacao_dia | DATE | NOT NULL | NULL |
| situacao_chave | ENUM | NOT NULL | 'NAO_PEGOU_A_CHAVE' |

**Primary Key**:
* `(id_situacao)`

**Unique Key**:
* `(id_situacao_laboratorio, id_situacao_aula, situacao_dia)`

**Foreign Key**:
* `id_situacao_laboratorio` → `laboratorios.id_laboratorio`
* `id_situacao_aula` → `aulas_ativas.id_aula_ativa`

**Indexes:**:
* `(id_situacao_aula)`
* `(id_situacao_laboratorio, id_situacao_aula, situacao_dia)`

---

## 🗂️ Tabela: `turnos`

| Coluna | Tipo | Restrições | default |
| --- | --- | --- | --- |
| id_turno | INTEGER | PK, AUTO_INCREMENT | NULL |
| nome_turno | VARCHAR(15) | NOT NULL | NULL |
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