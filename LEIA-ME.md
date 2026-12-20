# RoyVoiceStudioFy

Cópia (fork) do [VoiceStudio](https://github.com/debpalash/VoiceStudio), mantida por [@ojosuedoroi](https://github.com/ojosuedoroi), para clonagem de voz, narração e dublagem de vídeo **100% local**, no próprio computador, sem conta e sem mensalidade.

O código é o mesmo do projeto original. O README original, em inglês, continua em [README.md](README.md).

## O que ele faz

- **Clonagem de voz:** a partir de uma gravação curta e limpa (de 5 a 15 segundos é o ideal), gera fala nova com a mesma voz.
- **Criação de voz:** cria uma voz do zero a partir de uma descrição (idade, sotaque, tom, emoção).
- **Dublagem de vídeo:** transcreve, traduz e gera a fala no outro idioma, mantendo o tempo das falas. Atenção: ele **não** refaz o movimento da boca (lip sync).
- **Transcrição, ditado e audiobook** a partir de texto.
- Mais de 600 idiomas no catálogo, mas a qualidade varia de idioma para idioma e de motor para motor.

## Como funciona

1. O app (Electron) roda no Mac, no Windows ou no Linux e cria um ambiente Python local na primeira abertura.
2. Os modelos de voz (TTS) e de transcrição (ASR) são baixados do Hugging Face pelo gerenciador de modelos do próprio app.
3. Tudo é processado na máquina. Nos Macs com chip Apple, a GPU (Metal/MLX) é usada automaticamente.
4. O motor padrão é o OmniVoice (k2-fsa). Outros motores podem ser trocados no gerenciador de modelos.

## Como instalar

A forma recomendada é o instalador oficial assinado, da página de [releases do projeto original](https://github.com/debpalash/VoiceStudio/releases/latest). No Mac com chip Apple, use o arquivo `VoiceStudio-<versão>-mac-arm64.dmg` e confira o SHA256 com o `SHA256SUMS.txt` da mesma página. Esta cópia serve de backup e de base para personalizações; ela não publica instaladores próprios.

Requisitos: macOS 13.3 ou mais novo com chip Apple, 16 GB de RAM recomendados e uns 10 GB livres em disco.

## Licença e direitos de uso

- **Código:** [AGPL-3.0](LICENSE), a mesma licença do original. Ela já permite usar, copiar, modificar e distribuir, inclusive comercialmente. Em troca, quem distribuir ou oferecer como serviço uma versão modificada precisa publicar o código-fonte com a mesma licença. Esta cópia não pode trocar essa licença.
- **Modelos de voz:** cada modelo tem a sua própria licença. Os pesos do **OmniVoice (motor padrão) são CC-BY-NC, ou seja, de uso não comercial**. Para vídeos monetizados, anúncios, produtos ou clientes, use um motor com licença comercial (por exemplo, o VoxCPM2, Apache-2.0) e confira a licença no gerenciador de modelos antes.
- **Voz:** só clone a sua voz ou a de quem autorizou por escrito.

## Créditos

Projeto original: [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio), de Yupcha Softwares Private Limited e colaboradores. Os direitos autorais e os avisos de licença do original continuam valendo.
