# Relatório Técnico — DevSecOps Basics

**Organização:** Nexguard Security  
**Área:** DevSecOps | Segurança no Desenvolvimento de Software  
**Plataforma:** TryHackMe  
**Laboratório:** DevSecOps Basics  
**Data de conclusão/publicação informada:** 24/12/2026  
**Status:** Concluído

---

## 1. Visão geral

O laboratório **DevSecOps Basics** aborda os fundamentos de DevSecOps e a integração de práticas de segurança ao ciclo de desenvolvimento e operação de software.

A proposta central do tema é aproximar desenvolvimento, operações e segurança, incorporando considerações de segurança desde as etapas iniciais do ciclo de vida de uma aplicação e mantendo-as ao longo dos processos de construção, entrega e manutenção.

## 2. Objetivo

Compreender os conceitos fundamentais de DevSecOps e reconhecer como automação, colaboração e controles de segurança podem contribuir para processos de desenvolvimento e entrega de software mais seguros.

Entre os objetivos de aprendizagem associados ao tema estão:

- entender a relação entre DevOps e segurança;
- conhecer práticas e processos utilizados em ambientes de desenvolvimento modernos;
- compreender a importância de incorporar segurança ao ciclo de vida do software;
- reconhecer o papel da automação e da colaboração entre equipes.

## 3. Conceitos técnicos

### 3.1 DevOps

DevOps reúne práticas culturais e técnicas que aproximam as equipes de desenvolvimento (*Development*) e operações (*Operations*). Seu foco inclui colaboração, automação e melhoria do fluxo de entrega de software.

### 3.2 DevSecOps

DevSecOps amplia essa abordagem ao integrar segurança ao processo. Em vez de tratar a segurança como uma etapa isolada ou exclusivamente final, busca incorporá-la às atividades de planejamento, desenvolvimento, testes, implantação e operação.

### 3.3 CI/CD

Integração Contínua e Entrega/Implantação Contínua (*CI/CD*) descrevem práticas de automação do fluxo de alterações de software.

Pipelines CI/CD podem executar verificações e testes de forma recorrente. Quando configurados com controles de segurança, também podem ajudar a identificar problemas antes que uma alteração avance para ambientes posteriores.

### 3.4 Shift Left Security

O conceito de *Shift Left Security* propõe antecipar a consideração de segurança no ciclo de desenvolvimento. Isso pode incluir revisão de código, análise de dependências, testes e verificações automatizadas em fases iniciais.

O objetivo é identificar riscos mais cedo, quando sua correção tende a ser mais simples do que após a implantação.

### 3.5 Infrastructure as Code (IaC)

Infrastructure as Code consiste em definir e gerenciar infraestrutura por meio de arquivos e código, em vez de depender exclusivamente de configurações manuais.

A abordagem favorece repetibilidade e padronização, mas também exige atenção à segurança dos modelos, permissões, segredos e configurações declaradas.

### 3.6 Automação e gerenciamento de configurações

A automação pode reduzir tarefas manuais e tornar processos mais consistentes. O gerenciamento de configurações ajuda a manter ambientes alinhados com padrões definidos.

Essas práticas precisam ser acompanhadas de controles adequados, revisão de alterações e proteção de credenciais e informações sensíveis.

### 3.7 Monitoramento e orquestração

O monitoramento permite acompanhar o comportamento e a disponibilidade de sistemas e aplicações. A orquestração coordena a execução de componentes e tarefas em ambientes automatizados.

Em um contexto DevSecOps, essas capacidades também podem apoiar a identificação de comportamentos anormais e a manutenção de configurações seguras.

## 4. Segurança ao longo do ciclo de desenvolvimento

A integração de segurança pode ser considerada em diferentes momentos:

1. **Planejamento:** identificar requisitos e riscos de segurança.
2. **Desenvolvimento:** adotar práticas seguras de codificação e revisão.
3. **Integração e testes:** incorporar verificações automatizadas ao pipeline.
4. **Entrega e implantação:** revisar configurações, permissões e componentes antes da disponibilização.
5. **Operação:** monitorar sistemas, tratar vulnerabilidades e atualizar componentes.

Essa visão reforça que segurança é uma responsabilidade contínua e compartilhada, e não apenas uma verificação realizada no final do projeto.

## 5. Relação com cibersegurança

Os fundamentos de DevSecOps são relevantes para profissionais de segurança porque ajudam a compreender como aplicações e infraestruturas são construídas, testadas, implantadas e mantidas.

Entre as aplicações práticas desses conhecimentos estão:

- apoiar a identificação antecipada de falhas de segurança;
- compreender riscos em pipelines de CI/CD;
- reconhecer a importância de proteger credenciais e segredos;
- avaliar configurações de infraestrutura definidas como código;
- colaborar com equipes de desenvolvimento e operações;
- considerar monitoramento e correção contínua durante a operação.

Os exemplos desta seção representam aplicações gerais dos conceitos de DevSecOps, não resultados de testes específicos realizados no laboratório.

## 6. Competências relacionadas

- Fundamentos de DevOps e DevSecOps.
- Compreensão do ciclo de vida de desenvolvimento de software.
- Conceitos de CI/CD.
- Segurança integrada ao desenvolvimento (*Shift Left*).
- Fundamentos de Infrastructure as Code.
- Automação e gerenciamento de configurações.
- Colaboração entre desenvolvimento, operações e segurança.
- Visão de segurança contínua.

## 7. Resultado e evidências

A conclusão do laboratório foi informada pelo participante e divulgada em publicação no LinkedIn em **24/12/2026**.

**Escopo da evidência disponível:** a publicação confirma que o laboratório foi concluído. Não foram fornecidos neste relatório capturas das tarefas, configurações de pipeline, arquivos IaC ou resultados de ferramentas. Portanto, não são atribuídos ao participante comandos, implementações ou resultados técnicos que não estejam documentados.

## 8. Conclusão

O laboratório **DevSecOps Basics** contribui para a compreensão da integração entre desenvolvimento, operações e segurança. Seus conceitos demonstram a importância de incorporar controles de segurança ao longo de todo o ciclo de vida do software, com apoio de automação, colaboração e monitoramento.

Esse conhecimento amplia a visão sobre segurança de aplicações e infraestrutura e oferece uma base conceitual para estudos posteriores sobre pipelines seguros, análise de código, dependências, configurações e proteção de ambientes de implantação.

---

## Referência

- TryHackMe — **DevSecOps Basics**.

**Nexguard Security**  
*Defesa estratégica. Segurança ofensiva.*
