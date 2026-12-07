# ⚙️ AWS Security — Governança e Conformidade com AWS Config

Guia de revisão técnica e gabarito comentado da verificação de conhecimento do módulo **Segurança — AWS Config** (*AWS Training and Certification*), reunindo conceitos fundamentais de rastreamento de alterações de configuração, inventário contínuo de recursos, avaliação com regras personalizadas via **AWS Lambda** e notificações automatizadas.

---

## 📋 Visão Geral dos Tópicos Abordados

* **Propósito do AWS Config:** Monitoramento contínuo e rastreamento histórico de alterações nas configurações dos recursos da AWS.
* **Recursos Principais:** Descoberta automática e recuperação de inventário de recursos, além do envio de notificações quando ocorrem mudanças.
* **Regras Personalizadas (*Custom Rules*):** Integração com o **AWS Lambda** para programar lógicas próprias de validação de conformidade.
* **Fluxo de Eventos e Armazenamento:** Gravação do histórico e *snapshots* de configuração em buckets do **Amazon S3** e publicação de alertas via **Amazon SNS**.
* **Gatilhos de Avaliação (*Triggers*):** Execução automática de regras sempre que a configuração de um recurso associado é alterada.

---

## ✅ Gabarito Comentado (5/5 Acertos)

### Questão 1 — O que é o AWS Config? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| Uma ferramenta que ajuda a reduzir custos | ❌ Incorreta |
| Uma ferramenta que registra as chamadas da interface de programação de aplicativo (API) aos serviços da Amazon Web Services (AWS) em arquivos de log | ❌ Incorreta |
| Uma ferramenta que ajuda a configurar redes seguras na Amazon Web Services (AWS) | ❌ Incorreta |
| **Uma ferramenta que rastreia mudanças nos recursos** | ✅ **Correta** |

> **Justificativa Técnica:** O **AWS Config** permite avaliar, auditar e analisar continuamente as configurações dos recursos da AWS, registrando alterações de estado e relacionamentos entre recursos ao longo do tempo para garantir conformidade e governança.

---

### Questão 2 — Quais são os recursos do AWS Config? *(Múltipla escolha — DUAS respostas)*

| Alternativa | Classificação |
| :--- | :---: |
| Envio de notificação quando uma ameaça aos recursos da Amazon Web Services (AWS) é detectada. | ❌ Incorreta |
| Capacitação do usuário para configurar grupos de segurança mais seguros. | ❌ Incorreta |
| Verificação de uso de serviço para ver os limites do serviço. | ❌ Incorreta |
| **Envio de notificações quando ocorre uma alteração de configuração em um recurso da Amazon Web Services (AWS).** | ✅ **Correta** |
| **Recuperação de inventário de recursos da Amazon Web Services (AWS).** | ✅ **Correta** |

> **Justificativa Técnica:** O **AWS Config** descobre continuamente os recursos ativos na conta AWS, mantém um inventário detalhado de suas configurações e dispara notificações sempre que um recurso é criado, alterado ou excluído.

---

### Questão 3 — Qual ferramenta os clientes podem usar para definir regras personalizadas para o AWS Config? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| AWS CloudFormation | ❌ Incorreta |
| AWS Elastic Beanstalk | ❌ Incorreta |
| **AWS Lambda** | ✅ **Correta** |
| Gateway de API da Amazon | ❌ Incorreta |

> **Justificativa Técnica:** Além das regras geridas pré-configuradas (*AWS Config Managed Rules*), os clientes podem desenvolver regras personalizadas (*Custom Rules*) escrevendo a lógica de avaliação em funções do **AWS Lambda**, que são invocadas pelo AWS Config para validar a conformidade dos recursos.

---

### Questão 4 — Quais ações o AWS Config adota quando ocorre uma alteração de configuração em um serviço da Amazon Web Services (AWS)? *(Múltipla escolha — DUAS respostas)*

| Alternativa | Classificação |
| :--- | :---: |
| O AWS Config chama o AWS CloudTrail para registrar a alteração em arquivos de log. | ❌ Incorreta |
| **O AWS Config registra e armazena a alteração em um bucket do Amazon Simple Storage Service (Amazon S3).** | ✅ **Correta** |
| O AWS Config corrige a alteração se ela viola uma regra da Amazon Web Services (AWS). | ❌ Incorreta |
| O AWS Config chama o AWS Trusted Advisor para avaliar o nível de segurança dos aplicativos. | ❌ Incorreta |
| **O AWS Config usa o Amazon Simple Notification Service (Amazon SNS) para enviar uma notificação.** | ✅ **Correta** |

> **Justificativa Técnica:** Ao detectar uma alteração de configuração, o **AWS Config** atualiza o histórico e armazena os arquivos de configuração e *snapshots* em um bucket do **Amazon S3**, além de publicar alertas em tópicos do **Amazon SNS** para notificar equipes ou acionar automações.

---

### Questão 5 — Quando a regra do AWS Config associada a um recurso é avaliada? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| Quando uma função do AWS Lambda inicia a avaliação | ❌ Incorreta |
| **Quando a configuração do recurso é alterada** | ✅ **Correta** |
| Quando o recurso é iniciado | ❌ Incorreta |
| Quando o recurso é interrompido | ❌ Incorreta |

> **Justificativa Técnica:** O **AWS Config** monitora continuamente os recursos dentro do escopo configurado e aciona a avaliação das regras associadas sempre que ocorre uma alteração na configuração do recurso, verificando imediatamente se o novo estado permanece em conformidade.

---

## 🔗 Portfólio de Estudos em Segurança AWS

* **Ciclo de Vida de Segurança — Detecção:** [aws-security-detection-lifecycle-guide](../aws-security-detection-lifecycle-guide)
* **Auditoria e Governança com AWS CloudTrail:** [aws-cloudtrail-security-auditing-guide](../aws-cloudtrail-security-auditing-guide)
* **Governança e Conformidade com AWS Config:** `aws-config-compliance-governance-guide` *(este repositório)*
