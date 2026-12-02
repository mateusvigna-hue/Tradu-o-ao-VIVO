[LEIA-ME_1.md](https://github.com/user-attachments/files/35768798/LEIA-ME_1.md)
# Tradução ao vivo — inglês ⇄ português

Uma pessoa fala no celular, com ou sem fone com microfone. Quem abrir o link no navegador vê a tradução escrita na hora, sem instalar nada e sem criar conta.

- **Público:** `https://SEU-ENDERECO/` (tem QR Code na tela de quem fala)
- **Quem fala:** `https://SEU-ENDERECO/falar` (pede senha)

Aguenta tranquilamente 30 celulares conectados, e bem mais que isso.

---

## Como colocar no ar (cerca de 15 minutos, sem programar)

### 1. Guardar os arquivos no GitHub
1. Crie uma conta grátis em **github.com**.
2. Clique em **New repository**, dê o nome `traducao-ao-vivo` e clique em **Create repository**.
3. Clique em **uploading an existing file**.
4. Descompacte o .zip no seu computador e **arraste para a página todo o conteúdo da pasta**: `server.js`, `package.json`, `LEIA-ME.md` e a pasta `public` inteira.
5. Clique em **Commit changes**.

### 2. Publicar no Render
1. Crie uma conta em **render.com**. Pode entrar com a própria conta do GitHub.
2. Clique em **New +** e depois em **Web Service**, e escolha o repositório `traducao-ao-vivo`.
3. Preencha os campos:
   - **Language/Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `node server.js`
   - **Instance Type:** Free para testar, ou Starter (cerca de US$ 7/mês) para usar em eventos
4. Em **Environment Variables**, adicione:
   - `FALAR_PIN` = uma senha só sua, por exemplo `7391`
5. Clique em **Create Web Service**. Em 1 ou 2 minutos aparece o endereço, algo como `https://traducao-ao-vivo.onrender.com`.

Pronto. Abra `…onrender.com/falar` no celular de quem fala e mostre o QR Code para o público.

---

## No dia do evento
- **Celular de quem fala:** use o **Chrome no Android** (o melhor) ou o **Safari no iPhone**. Na primeira vez, permita o uso do microfone. O fone com microfone funciona normalmente, é só deixá-lo conectado antes de começar.
- Fale em frases naturais, com pequenas pausas. **Cada pausa vira uma legenda.**
- A tela fica acesa sozinha enquanto a página está aberta, quando o celular permite. Mesmo assim, desligue o bloqueio automático de tela por garantia.
- **Plano grátis do Render:** o servidor "dorme" depois de 15 minutos sem uso, e o primeiro acesso demora cerca de 1 minuto. **Abra o link uns 5 minutos antes** de começar. No plano Starter, isso não acontece.
- O botão **"Limpar tela do público"** apaga as legendas de todo mundo, para começar uma nova palestra.

---

## Qualidade da tradução (opcional)
Sem configurar nada, o app usa o tradutor público do Google, que é gratuito. Ele funciona bem, mas o Google não garante esse serviço. Para algo mais confiável e com tradução mais natural, crie uma chave gratuita do **DeepL** (deepl.com/pro-api, plano *API Free*, com 500 mil caracteres por mês) e adicione no Render:

- `DEEPL_API_KEY` = sua chave (termina em `:fx`)

Também aceita `GOOGLE_API_KEY`, do Google Cloud Translation.

Uma hora de palestra dá mais ou menos 50 a 60 mil caracteres. O plano grátis do DeepL cobre cerca de 8 horas por mês.

---

## Testar no computador (opcional)
Com o Node.js 18 ou mais novo instalado: `node server.js` e abra `http://localhost:3000/falar`. A senha padrão é `1234`.
