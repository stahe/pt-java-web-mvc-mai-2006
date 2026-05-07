# Desenvolvimento web MVC em Java

Este repositório contém recursos e exercícios que o ajudarão a aprender os fundamentos do desenvolvimento web em Java, utilizando **servlets** e **páginas JSP**.

> [!DICA]
> **Aceda ao curso completo:** [https://stahe.github.io/pt-java-web-mvc-mai-2006/](https://stahe.github.io/pt-java-web-mvc-mai-2006/)

---

## 📖 Introdução

O objetivo deste recurso é abordar os conceitos fundamentais da programação web em Java através de uma arquitetura **MVC de três camadas**. Este documento baseia-se no artigo de janeiro de 2005 «Desenvolvimento web em Java com Eclipse e Tomcat», acrescentando:
* A utilização do complemento **Eclipse WTP**.


* Uma estrutura baseada na **arquitetura de três camadas**.


* Um exemplo prático utilizando um **SGBD**.



## 🏗️ Arquitetura da aplicação

O projeto segue uma estrutura de três camadas para garantir a modularidade e a estabilidade do código:

**Camada web [web]** | Interface que permite ao utilizador controlar a aplicação e receber informações.

**Camada de negócio [business]** | Contém a lógica de negócio. Independente da interface (web, consola, etc.), é a camada mais estável.

**Camada de acesso aos dados [DAO]** | Gere o acesso a dados persistentes (SGBD) ou dados externos (sensores, rede).


## 🚀 Métodos de aprendizagem

Existem várias abordagens possíveis para este conteúdo, que vão desde a mais rápida até à mais eficaz:

1. **Abordagem para utilizadores experientes:** Instale as ferramentas e teste o código descarregado diretamente (apenas para programadores familiarizados com o Eclipse/WTP).


2. **Abordagem rápida:** Copie e cole o código seguindo o documento. Permite-lhe avançar rapidamente, mas alguns conceitos podem continuar a parecer-lhe «misteriosos».


3. **Abordagem guiada:** Idêntica ao método 2, mas consulte o documento de referência `[ref1]` (Introdução à programação web em Java) sempre que indicado.


4. **Abordagem recomendada:** Escreva todo o código à mão enquanto lê com atenção. Este é o método mais eficaz para compreender a lógica e corrigir os seus próprios erros de sintaxe.

