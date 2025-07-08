# 📚 Documentação do Banco de Dados

---

## 🗂️ Tabela: `aulas`

| Coluna         | Tipo | Restrições           |
|-----------------|------|---------------------|
| id_aula         | int  | PK, AUTO_INCREMENT  |
| horario_inicio  | time | NOT NULL            |
| horario_fim     | time | NOT NULL            |

✅ **Primary Key:** `id_aula`

---

## 🗂️ Tabela: `dias_semana`

| Coluna | Tipo | Restrições |
|---|---|---|
| id     | int         | PK, AUTO_INCREMENT |
| nome   | varchar(15) | NOT NULL |

---

## 🗂️ Tabela: `turnos`

| Coluna | Tipo | Restrições |
|---|---|---|
| id             | int         | PK, AUTO_INCREMENT |
| nome           | varchar(15) | NOT NULL, UNIQUE   |
| horario_inicio | time        | NOT NULL    |
| horario_fim    | time        | NOT NULL    |

---

## 🗂️ Tabela: `aulas_ativas`

| Coluna          | Tipo                           | Restrições                        |
|-----------------|--------------------------------|-----------------------------------|
| id_aula_ativa   | int                            | PK, AUTO_INCREMENT                |
| id_aula         | int                            | NOT NULL, FK → aulas.id_aula      |
| inicio_ativacao | date                           | DEFAULT NULL                      |
| fim_ativacao    | date                           | DEFAULT NULL                      |
| id_semana       | int                            | DEFAULT NULL, FK → dias_semana.id |
| id_turno        | int                            | DEFAULT NULL, FK → turnos.id      |
| tipo_aula       | enum('AULA','EVENTO','OUTROS') | NOT NULL, DEFAULT 0               |

✅ **Primary Key:** `id_aula_ativa`  
✅ **Foreign Key:** `id_aula` → `aulas.id_aula`  
✅ **Foreign Key:** `id_semana` → `dias_semana.id`  
✅ **Foreign Key:** `id_turno` → `turnos.id`

---

## 🗂️ Tabela: `laboratorios`

| Coluna           | Tipo                                       | Restrições                           |
|-------------------|--------------------------------------------|--------------------------------------|
| id_laboratorio    | int                                        | PK, AUTO_INCREMENT                   |
| nome_laboratorio  | varchar(100)                              | NOT NULL                             |
| disponibilidade   | enum('DISPONIVEL', 'INDISPONIVEL')         | NOT NULL, DEFAULT 'DISPONIVEL'       |
| tipo              | enum('LABORATORIO', 'SALA', 'EXTERNO')     | NOT NULL, DEFAULT 'LABORATORIO'      |

✅ **Primary Key:** `id_laboratorio`

---

## 🗂️ Tabela: `pessoas`

| Coluna        | Tipo          | Restrições           |
|----------------|---------------|----------------------|
| id_pessoa      | int           | PK, AUTO_INCREMENT   |
| nome_pessoa    | varchar(100)  | NOT NULL             |
| email_pessoa   | varchar(100)  | DEFAULT NULL         |

✅ **Primary Key:** `id_pessoa`

---

## 🗂️ Tabela: `usuarios`

| Coluna         | Tipo          | Restrições                      |
|-----------------|---------------|---------------------------------|
| id_usuario      | int           | PK, AUTO_INCREMENT              |
| id_pessoa       | int           | NOT NULL, FK → pessoas.id_pessoa |
| tipo_pessoa     | varchar(50)   | NOT NULL                        |
| situacao_pessoa | varchar(50)   | NOT NULL                        |
| grupo_pessoa    | varchar(50)   | DEFAULT NULL                     |

✅ **Primary Key:** `id_usuario`  
✅ **Foreign Key:** `id_pessoa` → `pessoas.id_pessoa`

---

## 🗂️ Tabela: `historicos`

| Coluna        | Tipo         | Restrições                          |
|----------------|--------------|-------------------------------------|
| id_historico   | int          | PK, AUTO_INCREMENT                  |
| id_usuario     | int          | NOT NULL, FK → usuarios.id_usuario |
| id_pessoa      | int          | NOT NULL, FK → pessoas.id_pessoa   |
| tabela         | varchar(100) | DEFAULT NULL                        |
| categoria      | varchar(100) | DEFAULT NULL                        |
| data_hora      | datetime     | NOT NULL                            |
| message        | text         | NOT NULL                            |
| chave_primaria | text         | NOT NULL                            |
| observacao     | text         | DEFAULT NULL                        |

✅ **Primary Key:** `id_historico`  
✅ **Foreign Keys:**  
- `id_usuario` → `usuarios.id_usuario`  
- `id_pessoa` → `pessoas.id_pessoa`

✅ **Indexes:**  
- `tabela`
- `data_hora`

---

## 🗂️ Tabela: `permissoes`

| Coluna                | Tipo | Restrições                               |
|------------------------|------|------------------------------------------|
| id_permissao_usuario   | int  | PK, FK → usuarios.id_usuario            |
| permissao              | int  | NOT NULL                                |

✅ **Primary Key:** `id_permissao_usuario`  
✅ **Foreign Key:** `id_permissao_usuario` → `usuarios.id_usuario`

---

## 🗂️ Tabela: `usuarios_especiais`

| Coluna                   | Tipo          | Restrições          |
|---------------------------|---------------|---------------------|
| id_usuario_especial       | int           | PK, AUTO_INCREMENT  |
| nome_usuario_especial     | varchar(100)  | NOT NULL            |

✅ **Primary Key:** `id_usuario_especial`

---

## 🗂️ Tabela: `semestres`

| Coluna        | Tipo         | Restrições          |
|---------------|--------------|---------------------|
| id_semestre   | int          | PK, AUTO_INCREMENT  |
| nome_semestre | Varchar(100) | NOT NULL 
| data_inicio   | date         | NOT NULL            |
| data_fim      | date         | NOT NULL            |

✅ **Primary Key:** `id_semestre`

---

## 🗂️ Tabela: `reservas_fixas`

| Coluna                     | Tipo   | Restrições                                                         |
|-----------------------------|--------|--------------------------------------------------------------------|
| id_reserva_fixa             | int    | PK, AUTO_INCREMENT                                                 |
| id_responsavel              | int    | FK → pessoas.id_pessoa, DEFAULT NULL                               |
| id_responsavel_especial     | int    | FK → usuarios_especiais.id_usuario_especial, DEFAULT NULL          |
| tipo_responsavel            | int    | NOT NULL                                                           |
| id_reserva_laboratorio      | int    | NOT NULL, FK → laboratorios.id_laboratorio                         |
| id_reserva_aula             | int    | NOT NULL, FK → aulas_ativas.id_aula_ativa                          |
| id_reserva_semestre         | int    | NOT NULL, FK → semestres.id_semestre                               |
| status_reserva              | int    | NOT NULL, DEFAULT 0                                                |
| tipo                        | int    | NOT NULL, DEFAULT 0                                                |

✅ **Primary Key:** `id_reserva_fixa`

✅ **Unique Constraint:**  
- `(id_reserva_laboratorio, id_reserva_aula, id_reserva_semestre)`

✅ **Foreign Keys:**  
- `id_responsavel` → `pessoas.id_pessoa`  
- `id_responsavel_especial` → `usuarios_especiais.id_usuario_especial`  
- `id_reserva_laboratorio` → `laboratorios.id_laboratorio`  
- `id_reserva_aula` → `aulas_ativas.id_aula_ativa`  
- `id_reserva_semestre` → `semestres.id_semestre`

✅ **Check Constraint:**  
- `check_tipo_responsavel`:  
  - tipo_responsavel = 0 → id_responsavel NOT NULL AND id_responsavel_especial IS NULL  
  - tipo_responsavel = 1 → id_responsavel IS NULL AND id_responsavel_especial NOT NULL  
  - tipo_responsavel = 2 → ambos NOT NULL

---

## ✅ 📌 Observações gerais
✅ **Engine:** InnoDB  
✅ **Charset:** utf8mb4  
✅ **Collation:** utf8mb4_0900_ai_ci  
