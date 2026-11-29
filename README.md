# OrçaFácil Pix — Web App + Android App Bundle (AAB)

Projeto completo para gerar orçamentos com **QR Code Pix (padrão EMVCo / Banco Central)**, envio direto para o **WhatsApp** e monetização por **Assinatura Mensal via Pix (R$ 19,90/mês)**, com compilação automática de `.aab` no GitHub Actions para a **Google Play Console Empresa**.

---

## Estrutura das Pastas

```text
├── .github/workflows/build-aab.yml   # Compila e assina o .aab automaticamente no GitHub
├── android-app/                      # Projeto Android Kotlin (WebView + Ícones + Target SDK 35)
└── web-app/                          # Frontend PWA + API PHP/MySQL de Assinatura Pix
    ├── index.html
    ├── database.sql
    └── api/
        ├── config.php
        ├── pix_brcode.php
        ├── criar_assinatura_pix.php
        ├── webhook_pix.php
        └── verificar_assinatura.php
```

---

## Passo 1: Hospedar o Web App (`web-app/`) no seu cPanel

1. Envie todo o conteúdo da pasta `web-app/` para o subdomínio desejado (ex: `orcamentos.scservico.com.br`).
2. Importe o arquivo `web-app/database.sql` no **phpMyAdmin**.
3. Edite `web-app/api/config.php` com os dados do banco MySQL e sua chave Pix (ou Access Token do Mercado Pago para baixa automática via `webhook_pix.php`).

---

## Passo 2: Configurar a URL no App Android (`android-app/`)

1. Abra `android-app/app/src/main/java/br/com/scservico/orcamentos/MainActivity.kt`.
2. Na linha 18, confirme a URL onde o `web-app/` foi hospedado:
   ```kotlin
   private val appUrl = "https://orcamentos.scservico.com.br"
   ```
3. Se desejar alterar o ID do pacote, edite `applicationId` em `android-app/app/build.gradle`.

---

## Passo 3: Gerar a Keystore e Subir no GitHub para Compilar o `.aab`

1. Gere sua chave de assinatura (execute uma única vez no terminal):
   ```bash
   keytool -genkey -v -keystore release.keystore -alias orcamentos_key -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Converta a keystore para Base64:
   * **Linux / Mac / Git Bash:** `base64 -w 0 release.keystore > keystore.txt`
   * **Windows PowerShell:** `[Convert]::ToBase64String([IO.File]::ReadAllBytes("release.keystore")) | Out-File keystore.txt`
3. No seu repositório do GitHub, acesse **Settings > Secrets and variables > Actions** e crie 4 Secrets:
   * `KEYSTORE_BASE64`: Conteúdo do arquivo `keystore.txt`
   * `KEYSTORE_PASSWORD`: Senha da keystore
   * `KEY_ALIAS`: `orcamentos_key`
   * `KEY_PASSWORD`: Senha da chave
4. Faça o upload de todas as pastas deste ZIP para a branch `main`.
5. Acesse a aba **Actions** no GitHub e baixe o artefato **`orcafacil-pix-release-aab`** (`app-release.aab`) para enviar na sua conta **Google Play Console Empresa**.
