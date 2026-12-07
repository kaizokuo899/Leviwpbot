const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const path = require('path');
const fs = require('fs');
const pino = require('pino');
const {
    default: makeWASocket,
    useMultiFileAuthState,
    DisconnectReason,
    fetchLatestBaileysVersion,
    makeCacheableSignalKeyStore
} = require('@whiskeysockets/baileys');

const app = express();
const server = http.createServer(app);
const io = new Server(server);

// Admin Password
const ADMIN_PASSWORD = "LEVI";

app.use(express.static(path.join(__dirname, 'public')));
app.use(express.json());

let sock = null;
let botState = {
    status: "Offline",
    connectedNumber: "Not Connected"
};

// WhatsApp Connection & Pairing Function
async function connectWhatsApp(phoneNumber = null) {
    const { state, saveCreds } = await useMultiFileAuthState('./auth_session');
    const { version } = await fetchLatestBaileysVersion();

    sock = makeWASocket({
        version,
        logger: pino({ level: 'silent' }),
        printQRInTerminal: false,
        auth: {
            creds: state.creds,
            keys: makeCacheableSignalKeyStore(state.keys, pino({ level: 'silent' }))
        },
        browser: ["Ubuntu", "Chrome", "20.0.04"]
    });

    // Pairing Code Generate Karein (Agar pehle se paired nahi hai)
    if (!sock.authState.creds.registered && phoneNumber) {
        setTimeout(async () => {
            try {
                const cleanNumber = phoneNumber.replace(/[^0-9]/g, '');
                const code = await sock.requestPairingCode(cleanNumber);
                const formattedCode = code?.match(/.{1,4}/g)?.join('-') || code;

                io.emit('pairing_code', formattedCode);
                io.emit('log', { type: 'success', msg: `🔑 Pairing Code: ${formattedCode}` });
            } catch (err) {
                io.emit('log', { type: 'error', msg: `❌ Pairing Error: ${err.message}` });
            }
        }, 3000);
    }

    sock.ev.on('creds.update', saveCreds);

    // Connection Status Update
    sock.ev.on('connection.update', (update) => {
        const { connection, lastDisconnect } = update;

        if (connection === 'open') {
            const userJid = sock.user?.id?.split(':')[0] || phoneNumber || "Connected";
            botState.status = "Online";
            botState.connectedNumber = userJid;
            io.emit('status_update', botState);
            io.emit('log', { type: 'success', msg: `✅ WhatsApp Connected: +${userJid}` });
        }

        if (connection === 'close') {
            const statusCode = lastDisconnect?.error?.output?.statusCode;
            const shouldReconnect = statusCode !== DisconnectReason.loggedOut;

            botState.status = "Offline";
            botState.connectedNumber = "Not Connected";
            io.emit('status_update', botState);
            io.emit('log', { type: 'error', msg: `⚠️ Connection closed. Reconnecting: ${shouldReconnect}` });

            if (shouldReconnect) {
                connectWhatsApp();
            } else {
                // Logged out hone par purana session clear karein
                if (fs.existsSync('./auth_session')) {
                    fs.rmSync('./auth_session', { recursive: true, force: true });
                }
            }
        }
    });

    // Bot Commands Handler
    sock.ev.on('messages.upsert', async ({ messages }) => {
        const msg = messages[0];
        if (!msg.message || msg.key.fromMe) return;

        const from = msg.key.remoteJid;
        const text = msg.message.conversation || msg.message.extendedTextMessage?.text || "";

        if (text) {
            io.emit('log', { type: 'info', msg: `📩 [${from.split('@')[0]}]: ${text}` });
        }

        // Basic Commands
        const cmd = text.trim().toLowerCase();
        if (cmd === '!ping') {
            await sock.sendMessage(from, { text: '⚡ *L3V1 BOT ONLINE* — Kyoka Suigetsu Active.' });
        } else if (cmd === '!menu') {
            await sock.sendMessage(from, {
                text: `⚔️ *L3V1 CONTROL MENU* ⚔️\n\n• *!ping* - Check bot speed\n• *!menu* - Show commands\n\n_Controlled via Web Dashboard_`
            });
        }
    });
}

// Dashboard WebSocket Controls
io.on('connection', (socket) => {
    socket.emit('status_update', botState);

    // 1. Pair & Start
    socket.on('start_bot', async (data) => {
        if (data.password !== ADMIN_PASSWORD) {
            return socket.emit('log', { type: 'error', msg: '❌ Wrong Master Password!' });
        }
        socket.emit('log', { type: 'info', msg: `⏳ Requesting pairing code for +${data.phone}...` });
        await connectWhatsApp(data.phone);
    });

    // 2. Remote Message / Command Send
    socket.on('send_command', async (data) => {
        if (data.password !== ADMIN_PASSWORD) {
            return socket.emit('log', { type: 'error', msg: '❌ Wrong Master Password!' });
        }
        if (!sock || botState.status !== "Online") {
            return socket.emit('log', { type: 'error', msg: '⚠️ Bot is Offline! Pair first.' });
        }

        try {
            let jid = data.targetId.includes('@')
                ? data.targetId.trim()
                : `${data.targetId.replace(/[^0-9]/g, '')}@s.whatsapp.net`;

            await sock.sendMessage(jid, { text: data.commandText });
            io.emit('log', { type: 'success', msg: `🚀 Sent to ${jid}: ${data.commandText}` });
        } catch (err) {
            io.emit('log', { type: 'error', msg: `❌ Failed: ${err.message}` });
        }
    });

    // 3. Logout & Reset Session
    socket.on('stop_bot', async (data) => {
        if (data.password !== ADMIN_PASSWORD) {
            return socket.emit('log', { type: 'error', msg: '❌ Wrong Master Password!' });
        }
        if (sock) {
            try { await sock.logout(); } catch (e) {}
            sock = null;
        }
        if (fs.existsSync('./auth_session')) {
            fs.rmSync('./auth_session', { recursive: true, force: true });
        }
        botState.status = "Offline";
        botState.connectedNumber = "Not Connected";
        io.emit('status_update', botState);
        io.emit('log', { type: 'error', msg: '🛑 Bot Logged Out & Session Cleared.' });
    });
});

// Auto-connect agar session pehle se saved hai
if (fs.existsSync('./auth_session/creds.json')) {
    connectWhatsApp();
}

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
    console.log(`🔥 Aizen Control Panel running at http://localhost:${PORT}`);
});
