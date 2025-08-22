# Vouchers 99 – CRAS

Aplicativo **Next.js + Prisma** para **reservar** códigos na **Google Sheets (B/C)**, **enviar WhatsApp** (Twilio/Z-API/WATI), registrar no banco e permitir **exportações**.

## Passo a passo rápido (Vercel + Neon + Twilio)
1. Crie a planilha: **B2:B** = códigos; **C2:C** vazio (será preenchido com o **NOME**).
2. Google Cloud → habilite **Google Sheets API**; crie **Service Account**; gere **chave JSON**; compartilhe a planilha com o e-mail do service account como **Editor**.
3. Banco: crie uma instância **PostgreSQL (Neon)** e copie a `DATABASE_URL` (com `sslmode=require`).
4. Suba o projeto no **GitHub** e importe na **Vercel** **ou** use o ZIP flat para Deploy por Upload.
5. Na Vercel, **Environment Variables**:
   - `DB_PROVIDER=postgresql`
   - `DATABASE_URL=...`
   - `JWT_SECRET=...`
   - `ENCRYPTION_KEY=` (32 chars)
   - `GOOGLE_SHEETS_SPREADSHEET_ID` = ID da planilha
   - `GOOGLE_SHEETS_TAB_NAME=Vouchers`
   - `GOOGLE_APPLICATION_CREDENTIALS_JSON` = conteúdo do JSON
   - **WhatsApp** (`WHATSAPP_PROVIDER` = `twilio|zapi|wati` + chaves)
6. **Build Command**: `npx prisma migrate deploy && npm run build`
7. Crie o **usuário técnico** e acesse `/login`.
