# 🔧 Sistema de Gestão de Oficina Mecânica — Banco de Dados

Modelagem lógica e relacional de um banco de dados desenvolvido para o gerenciamento completo de uma oficina mecânica, abrangendo o cadastro de clientes, veículos, equipes técnicas, catálogo de peças/serviços e controle de Ordens de Serviço (OS).

---

## 📋 Visão Geral do Modelo

O esquema foi projetado em **MySQL** (modelado via MySQL Workbench) e segue as boas práticas de normalização para garantir a integridade dos dados e o histórico financeiro das operações.

### Entidades e Responsabilidades

| Tabela | Descrição |
| :--- | :--- |
| **`cliente`** | Armazena os dados cadastrais e de contato dos proprietários (Pessoa Física ou Jurídica). |
| **`veiculo`** | Registra os veículos atendidos, vinculando cada automóvel ao seu respectivo cliente. |
| **`equipe`** | Define os times de trabalho da oficina (ex: Mecânica Geral, Elétrica, Funilaria). |
| **`mecanico`** | Cadastro dos profissionais, suas especialidades e a equipe à qual pertencem. |
| **`servico_referencia`** | Catálogo padrão de mão de obra com valor/hora e tempo estimado de execução. |
| **`peca`** | Inventário de peças, contendo código, descrição, preço base e saldo em estoque. |
| **`ordem_servico`** | Entidade central que registra o atendimento, datas, status, autorização do cliente e valor total. |
| **`os_servico`** | Tabela associativa que detalha os serviços executados e horas trabalhadas em cada OS. |
| **`os_peca`** | Tabela associativa que registra as peças utilizadas e suas quantidades em cada OS. |

---

## 🔗 Relacionamentos e Cardinalidades

* **Cliente $\rightarrow$ Veículo (`1:N`):** Um cliente pode possuir vários veículos cadastrados, mas cada veículo pertence a apenas um cliente.
* **Equipe $\rightarrow$ Mecânico (`1:N`):** Uma equipe reúne vários mecânicos, enquanto cada mecânico está alocado em uma equipe.
* **Veículo $\rightarrow$ Ordem de Serviço (`1:N`):** Um veículo pode passar por diversas manutenções ao longo do tempo, gerando múltiplas OS.
* **Equipe $\rightarrow$ Ordem de Serviço (`1:N`):** Cada OS é atribuída a uma equipe responsável pela execução.
* **Ordem de Serviço $\leftrightarrow$ Serviço (`N:N`):** Resolvido pela tabela **`os_servico`**, permitindo adicionar múltiplos serviços a uma OS.
* **Ordem de Serviço $\leftrightarrow$ Peça (`N:N`):** Resolvido pela tabela **`os_peca`**, permitindo incluir diversas peças em uma OS.

---

## 💡 Regras de Negócio Aplicadas

* **Preservação de Histórico Financeiro:** As tabelas `os_servico` e `os_peca` possuem o campo `valor_unitario_aplicado`. Isso garante que reajustes futuros nas tabelas `peca` ou `servico_referencia` não alterem os valores de ordens de serviço já emitidas.
* **Controle de Autorização:** A tabela `ordem_servico` conta com os campos `autorizada_cliente` (`TINYINT`) e `data_autorizacao` (`DATETIME`) para rastrear a aprovação do orçamento antes da execução.
* **Rastreabilidade de Status:** O campo `status` (`ENUM`) controla o ciclo de vida do atendimento (ex: *Em análise, Aguardando aprovação, Em execução, Concluída, Cancelada*).

---

## 🛠️ Tecnologias Utilizadas

* **SGBD:** MySQL
* **Ferramenta de Modelagem:** MySQL Workbench (EER Diagram)

---

## 🚀 Como Utilizar

1. Clone este repositório:
   ```bash
   git clone https://github.com
   ```
2. Abra o arquivo `.mwb` no **MySQL Workbench** para visualizar o diagrama ou execute o script `.sql` no seu servidor MySQL para criar a estrutura do banco.
