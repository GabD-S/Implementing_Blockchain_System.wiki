# 🏠 Bem-vindo à Wiki do Storage Market

**Storage Market** é um sistema de armazenamento descentralizado que combina o poder da **Blockchain (Substrate/ink!)**, **IPFS** e **Magic Wormhole** para criar um marketplace seguro e peer-to-peer para distribuição de conteúdo educacional.

---

## 🌟 Vantagens Principais

*   **🗽 Soberania Digital**: Os dados são armazenados e transferidos diretamente entre pares, eliminando a dependência de servidores centralizados localizados em jurisdições estrangeiras.

*   **💰 Autonomia Econômica**: Um marketplace aberto onde qualquer pessoa pode monetizar sua capacidade de armazenamento, com preços determinados por oferta e demanda.

*   **🔒 Segurança & Privacidade**: Transferências criptografadas ponta-a-ponta usando Magic Wormhole. A persistência de dados é gerenciada pelo IPFS com endereçamento por conteúdo, garantindo integridade.

*   **💸 Eficiência de Custos**: Ao remover intermediários, os custos de armazenamento podem ser significativamente menores que provedores de nuvem tradicionais.

---

## 🦄 O Que Torna Este Projeto Único?

Diferente de soluções típicas de armazenamento descentralizado que dependem apenas do IPFS ou de provas complexas de armazenamento em blockchain, o **Storage Market** introduz uma **Arquitetura Híbrida On-chain/Off-chain**:

1.  **📜 Smart Contracts** gerenciam a lógica de negócios (acordos, pagamentos, reputação) na blockchain.

2.  **🤖 Provider Daemons** atuam como agentes autônomos off-chain, escutando a blockchain e orquestrando o armazenamento físico.

3.  **🔐 Magic Wormhole** é usado para a *camada de transporte*, garantindo que a transferência de dados seja efêmera, segura e P2P, enquanto o IPFS gerencia a *camada de persistência*.

Esta separação de responsabilidades permite que o sistema seja **escalável** (dados pesados não congestionam a blockchain) e **amigável ao usuário** (códigos de transferência simples).

---

## 📚 Seções da Documentação

Explore a documentação completa do projeto:

| Seção | Descrição |
|-------|-----------|
| **[🏗️ Arquitetura](Architecture)** | Visão geral de alto nível dos componentes do sistema |
| **[💻 Smart Contract](Smart-Contract)** | Análise profunda da lógica Rust/ink! no Substrate |
| **[🖥️ Provider Daemon](Provider-Daemon)** | Como funciona o agente autônomo |
| **[🌐 Frontend DApp](Frontend-DApp)** | A interface do usuário para o marketplace |
| **[⚙️ Guia de Configuração](Setup-Guide)** | Instruções passo a passo para executar o projeto |

---

## 🚀 Começando Rapidamente

1. **📖 Leia a [Arquitetura](Architecture)** para entender como o sistema funciona
2. **⚙️ Siga o [Guia de Configuração](Setup-Guide)** para instalar as dependências
3. **🎮 Experimente a DApp** e crie seu primeiro contrato de armazenamento!

---

## 🎯 Casos de Uso

O Storage Market é ideal para:

- **🎓 Instituições Educacionais**: Distribuir conteúdo educacional sem depender de plataformas proprietárias
- **🏛️ Órgãos Governamentais**: Armazenar dados sensíveis em infraestrutura nacional/regional
- **🔬 Pesquisadores**: Compartilhar datasets e resultados de forma descentralizada
- **💼 Empresas**: Reduzir custos de armazenamento em nuvem mantendo controle total

---

## 🤝 Contribuindo

Este é um projeto de código aberto! Contribuições são bem-vindas:

- 🐛 Reporte bugs e problemas
- 💡 Sugira novas funcionalidades
- 📝 Melhore a documentação
- 🔧 Envie pull requests

---

## 📞 Suporte

Precisa de ajuda? 

- 📖 Consulte a documentação completa nas seções acima
- 💬 Abra uma issue no repositório
- 📧 Entre em contato com a equipe de desenvolvimento