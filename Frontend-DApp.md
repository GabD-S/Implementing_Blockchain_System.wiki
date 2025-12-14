# Storage DApp (Frontend)

The **Storage DApp** is a modern web application built with **React** and **TypeScript**. It serves as the control center for users to manage their storage contracts.

## 🎨 User Experience

The UI is designed to be simple and intuitive, abstracting the complexities of blockchain and P2P networking.

*   **Real-time Logs**: Users can see exactly what's happening in the background (Wormhole connection, IPFS pinning).
*   **Drag & Drop**: Easy file upload interface.
*   **QR Codes**: Seamless transfer of Wormhole codes to mobile devices.

## 🔧 Technical Implementation

### State Management
The app uses React hooks (`useState`, `useEffect`) to manage the application state, including the connection to the backend daemon.

### Server-Sent Events (SSE)
To provide real-time feedback without polling, the frontend connects to the daemon's event stream.

```tsx
// storage-dapp/src/ui/App.tsx

// ===== SSE =====
useEffect(() => {
  try {
    const es = new EventSource('http://127.0.0.1:8088/wormhole/logs')
    es.onmessage = e => addLog(e.data)
    es.onerror = () => {
      // Silencioso - servidor pode não estar rodando
    }
    return () => es.close()
  } catch (err) {
    // Silencioso
  }
}, [])
```

### Contract Interaction
The DApp interacts with the Smart Contract to create proposals and monitor deal status.

```tsx
async function handleCreateDeal() {
    // ... validation ...
    
    // Call the backend to start the Wormhole process
    const res = await fetch('http://127.0.0.1:8088/wormhole/send', {
        method: 'POST',
        body: JSON.stringify({ filename: fileName })
    });
    
    // ... handle response ...
}
```
