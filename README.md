# Precivus AI para Android

Precificação de produtos alimentícios: insumos, preparos, receitas, orçamentos e simulações, com apoio de inteligência artificial. Esta é a versão para celular Android (8 ou mais recente) do aplicativo para Windows.

**Download direto da versão mais recente:**
https://github.com/ruycker22-ship-it/PrecivusAI-Android/releases/latest/download/precivus-ai.apk

Notas e SHA-256 de cada versão: [página de releases](https://github.com/ruycker22-ship-it/PrecivusAI-Android/releases/latest).

## Como instalar

1. No celular, baixe o arquivo `precivus-ai.apk` pelo link acima.
2. Abra o arquivo baixado. O Android vai avisar que **instalar aplicativos desta fonte está bloqueado**.
3. Toque em **Configurações** e ative **Permitir desta fonte** para o navegador (ou gerenciador de arquivos) que você usou.
4. Volte e toque em **Instalar**.
5. Depois de instalar, você pode desativar a permissão de novo.

## Por que o Android pede autorização de "fonte desconhecida"?

O Android só instala sem aviso os aplicativos que vêm da loja oficial (Google Play). Este aplicativo é distribuído direto por aqui, então o sistema pede a sua autorização uma vez, para o aplicativo que fez o download. Isso é uma proteção do Android, e não indica defeito no arquivo.

## Como conferir que o arquivo é autêntico

O arquivo só deve ser baixado deste endereço (`github.com/ruycker22-ship-it/PrecivusAI-Android`). Para ter certeza de que não foi alterado:

- **SHA-256 do arquivo:** cada release informa o hash do `precivus-ai.apk`. No Windows, rode `Get-FileHash precivus-ai.apk -Algorithm SHA256` no PowerShell e compare com o valor da release.
- **Assinatura do aplicativo:** todo APK é assinado com a mesma chave. O Android recusa instalar uma atualização assinada por outra chave, então ninguém consegue substituir o aplicativo instalado por uma versão adulterada. A impressão digital (SHA-256) do certificado é:

```
71:6E:02:CA:E2:1B:56:F4:3C:3A:DB:FD:D7:03:14:CC:4C:0A:F0:49:54:83:BE:0B:5E:36:6D:5E:C9:3D:1E:20
```

(Confira com `apksigner verify --print-certs precivus-ai.apk`, linha "certificate SHA-256 digest".)

## Privacidade

Os dados ficam no seu aparelho. Política de privacidade: https://ruycker22-ship-it.github.io/precivus-site/privacidade.html
