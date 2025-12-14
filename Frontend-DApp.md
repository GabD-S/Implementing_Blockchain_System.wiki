# 🌐 DApp de Armazenamento (Frontend)

A **DApp de Armazenamento** é uma aplicação web moderna construída com **React** e **TypeScript**. Ela serve como centro de controle para usuários gerenciarem seus contratos de armazenamento.

---

## 🎨 Experiência do Usuário

A interface foi projetada para ser simples e intuitiva, abstraindo as complexidades da blockchain e redes P2P:

*   **📝 Logs em Tempo Real**: Visualize exatamente o que está acontecendo nos bastidores (conexão Wormhole, fixação IPFS)
*   **📤 Drag & Drop**: Interface facilitada para upload de arquivos
*   **📱 QR Codes**: Transferência simplificada de códigos Wormhole para dispositivos móveis
*   **📊 Dashboard**: Visualização clara de contratos ativos e histórico de transações

---

## 🔧 Implementação Técnica

### Gerenciamento de Estado
A aplicação utiliza React hooks (`useState`, `useEffect`) para gerenciar o estado da aplicação, incluindo a conexão com o daemon backend.

### Server-Sent Events (SSE)
Para fornecer feedback em tempo real sem polling, o frontend conecta-se ao stream de eventos do daemon:

```tsx
// storage-dapp/src/ui/App.tsx

// ===== SSE para Logs em Tempo Real =====
useEffect(() => {
  try {
    const es = new EventSource('http://127.0.0.1:8088/wormhole/logs')
    es.onmessage = e => addLog(e.data)
    es.onerror = () => {
      // Silencioso - servidor pode não estar rodando
    }
    return () => es.close()
  } catch (err) {
    // Tratamento silencioso de erros
  }
}, [])
```

### Interação com Smart Contract
A DApp interage com o Smart Contract para criar propostas e monitorar o status dos contratos:

```tsx
async function handleCreateDeal() {
    // ... validação de entrada ...
    
    // Chama o backend para iniciar o processo Wormhole
    const res = await fetch('http://127.0.0.1:8088/wormhole/send', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ filename: fileName })
    });
    
    // ... processa resposta e atualiza UI ...
}
```

### Integração com Carteiras Web3
A aplicação se conecta com a extensão Polkadot.js para gerenciar identidade e assinatura de transações:

```tsx
// Conexão com carteira Polkadot
const { web3Accounts, web3Enable } = await import('@polkadot/extension-dapp');
await web3Enable('Storage Market DApp');
const accounts = await web3Accounts();
```

---

## 🚀 Funcionalidades Principais

| Recurso | Descrição |
|---------|-----------|
| **Upload de Arquivos** | Interface drag-and-drop com preview |
| **Geração de Códigos** | Códigos Wormhole automáticos com QR |
| **Monitoramento** | Acompanhamento de transferências em tempo real |
| **Gestão de Contratos** | Visualização, renovação e histórico |

---

## 📚 Recursos Relacionados

- 🏗️ [Arquitetura do Sistema](Architecture.md)
- 🖥️ [Provider Daemon](Provider-Daemon.md)
- 💻 [Smart Contract](Smart-Contract.md)