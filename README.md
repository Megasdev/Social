# NEXO — Rede Social, Mensagens Diretas & Comunidades

Plataforma social monocromática completa (Noir & Branco Puro) pronta para publicação no **Firebase Hosting + Authentication + Cloud Firestore**.

## Como subir para o Firebase em 2 minutos

1. No Console do Firebase (https://console.firebase.google.com), crie ou abra seu projeto:
   - Ative **Authentication → Sign-in method → Google**.
   - Ative **Firestore Database** e publique o conteúdo de `firestore.rules`.
2. Abra `index.html` e substitua os campos de `FIREBASE_CONFIG` (logo no início da tag `<script type="module">`) pelas credenciais Web do seu projeto Firebase.
3. Faça o deploy via Firebase CLI:
   ```bash
   firebase login
   firebase init hosting
   firebase deploy
   ```
   Ou faça upload direto do arquivo `index.html` em qualquer provedor estático.
