# Plano para Implementaçêo de Sistema Open Source de Gestêo Hospitalar

## Resumo Executivo

É possível implementar uma soluçêo open source completa para gestêo
hospitalar com atendimento ao público via chat, consulta de agenda e
gestêo interna. A recomendaçêo arquitetural é separar **o núcleo
hospitalar (HIS/EMR)** da **camada de atendimento ao paciente**.

Soluçêo recomendada:

-   **Core hospitalar:** Bahmni
-   **Atendimento ao paciente (chat):** Chatwoot
-   **Autenticaçêo e gestêo de identidade:** Keycloak
-   **Portal do paciente:** Web app próprio
-   **Banco de dados:** PostgreSQL
-   **Integraçêo:** APIs REST + padrêo FHIR

Essa abordagem permite escalabilidade, interoperabilidade e
independência tecnológica.

------------------------------------------------------------------------

# 1. Problema a Resolver

O sistema deve atender três domínios principais:

## 1.1 Atendimento ao público

Funcionalidades desejadas:

-   Chat para atendimento ao paciente
-   Consulta de agenda médica
-   Solicitaçêo de agendamento
-   Confirmaçêo ou remarcaçêo de consultas
-   Orientações e dúvidas

## 1.2 Operaçêo clínica

A equipe médica e administrativa precisa de:

-   Cadastro de pacientes
-   Agenda médica
-   Prontuário eletrônico
-   Prescriçêo e exames
-   Gestêo de internaçêo
-   Gestêo de leitos
-   Farmácia e estoque
-   Relatórios e faturamento

## 1.3 Gestêo e governança

-   Controle de acesso por perfil
-   Auditoria de dados
-   LGPD e segurança
-   Integraçêo com outros sistemas
-   Indicadores de gestêo

------------------------------------------------------------------------

# 2. Sistemas Open Source Avaliados

## Bahmni

Prós: - Sistema hospitalar completo - Integra prontuário, laboratório e
estoque - Forte em ambiente hospitalar

Contras: - Interface de atendimento ao paciente limitada - Necessidade
de portal externo

## OpenEMR

Prós: - Forte em prontuário eletrônico - Portal do paciente integrado -
Agenda avançada

Contras: - Menos robusto para hospital com internaçêo complexa

## GNU Health

Prós: - Forte em saúde pública - Arquitetura robusta

Contras: - Implantaçêo mais complexa - Maior esforço técnico

------------------------------------------------------------------------

# 3. Arquitetura Recomendada

## Camada 1 --- Atendimento ao Paciente

-   Portal Web
-   Chat (Chatwoot)
-   Bot de triagem
-   Consulta de agenda
-   Notificações

## Camada 2 --- Integraçêo

-   API Gateway
-   Serviço de agenda
-   Serviço de notificações
-   Logs e auditoria

## Camada 3 --- Core Hospitalar

-   Bahmni
-   Prontuário
-   Agenda clínica
-   Cadastro de paciente
-   Exames
-   Farmácia
-   Faturamento

## Camada 4 --- Governança

-   Keycloak (SSO)
-   PostgreSQL
-   Backups
-   Monitoramento
-   Segurança LGPD

------------------------------------------------------------------------

# 4. Stack Tecnológica Recomendada

Core Hospitalar: - Bahmni

Comunicaçêo e atendimento: - Chatwoot

Autenticaçêo: - Keycloak

Backend API: - NodeJS (NestJS) ou Python (FastAPI)

Banco de dados: - PostgreSQL

Infraestrutura: - Docker - Kubernetes (opcional)

Integraçêo: - APIs REST - Padrêo FHIR

------------------------------------------------------------------------

# 5. MVP (Produto Mínimo Viável)

## Público

-   Chat no site
-   Consulta de agenda
-   Solicitaçêo de agendamento
-   Confirmaçêo ou cancelamento
-   Notificações

## Interno

-   Cadastro de paciente
-   Agenda médica
-   Prontuário básico
-   Filas de atendimento
-   Relatórios operacionais

------------------------------------------------------------------------

# 6. Riscos do Projeto

Principais riscos:

-   Customizaçêo excessiva no início
-   Falta de padronizaçêo de processos
-   Governança de dados fraca
-   Perfis de acesso mal definidos
-   Falta de gestêo do produto

------------------------------------------------------------------------

# 7. Plano de Implementaçêo

## Fase 0 --- Descoberta (2--4 semanas)

-   Mapeamento de processos
-   Arquitetura
-   Backlog do projeto

## Fase 1 --- Fundaçêo Técnica (3--5 semanas)

-   Infraestrutura
-   Instalaçêo do Bahmni
-   Configuraçêo do banco
-   Autenticaçêo Keycloak

## Fase 2 --- Agenda e Cadastro (4--6 semanas)

-   Cadastro de pacientes
-   Agenda médica
-   Portal de consulta de horários

## Fase 3 --- Atendimento via Chat (4--6 semanas)

-   Implantaçêo do Chatwoot
-   Filas de atendimento
-   Integraçêo com agenda

## Fase 4 --- Gestêo Clínica (6--10 semanas)

-   Prontuário eletrônico
-   Prescrições
-   Solicitaçêo de exames

## Fase 5 --- Expansêo Hospitalar (6--12 semanas)

-   Internaçêo
-   Leitos
-   Farmácia
-   Laboratório
-   Relatórios gerenciais

------------------------------------------------------------------------

# 8. Decisêo Recomendada

Arquitetura final:

Bahmni + Chatwoot + Portal Web + Keycloak + PostgreSQL

Benefícios:

-   Sem custo de licença
-   Alta flexibilidade
-   Independência tecnológica
-   Escalabilidade
-   Base para interoperabilidade com padrões de saúde
