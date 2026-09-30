# Lector — Downloads

[Site oficial](https://lector.vektaops.com.br) · [Baixar a versão mais recente](https://github.com/keyttaro/lector-releases/releases/latest)

Inteligência documental para organizar arquivos, trabalhar com PDFs, reconstituir conversas do WhatsApp, montar dossiês e criar automações. Manual, glossário e dois temas incluídos.

| Plataforma | Arquitetura | Arquivos |
|---|---|---|
| Windows | x64 | `.exe` |
| macOS Apple Silicon | arm64 | `.dmg`, `.zip` |
| macOS Intel | x64 | `.dmg`, `.zip` |
| Linux | x64 | `.AppImage` |
| Ubuntu / Debian | x64 | `.deb` |
| Fedora | x64 | `.rpm` |

O nome do arquivo identifica a versão, o sistema e a arquitetura. Consulte o `SHA256SUMS.txt` da release para verificar o download. As distribuições Linux são novas; a validação de instalação e uso depende da distribuição.

## Conversão e IA

Microsoft MarkItDown e o runtime de conversão vêm incorporados ao Lector. O OCR em português e inglês também está incluído. Não é necessário instalar Docker ou Python para usar o aplicativo.

Recursos de IA são opcionais e usam a configuração do usuário (Groq, OpenAI ou Gemini). As operações enviam o conteúdo necessário ao provedor escolhido. Assinaturas de chatbots não são automaticamente créditos de API.

## Instalar

- **Windows:** abra o `.exe`.
- **Mac:** abra o `.dmg` da arquitetura correta e arraste Lector para Aplicativos.
- **Ubuntu/Debian:** `sudo apt install ./Lector-1.1.1-linux-amd64.deb`.
- **Fedora:** `sudo dnf install ./Lector-1.1.1-linux-x86_64.rpm`.
- **AppImage:** conceda permissão de execução nas propriedades e abra; algumas distribuições precisam de FUSE 2.

Os instaladores atuais não possuem certificado comercial ou notarização Apple. Verifique a origem antes de confirmar a abertura nas opções de segurança do sistema.

Windows oferece verificação automática de atualizações; Mac baixa o instalador para atualização manual. No Linux, instale o pacote da nova versão.
